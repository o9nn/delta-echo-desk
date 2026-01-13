# Performance Issues Analysis

This document catalogs performance anti-patterns, N+1 queries, unnecessary re-renders, and inefficient algorithms found in the Delta Chat Desktop codebase.

## Table of Contents
1. [React Re-render Issues](#1-react-re-render-issues)
2. [N+1 Query Patterns](#2-n1-query-patterns)
3. [Inefficient Algorithms](#3-inefficient-algorithms)
4. [Memory Leaks](#4-memory-leaks)
5. [Recommendations](#5-recommendations)

---

## 1. React Re-render Issues

### 1.1 Inline Object Creation in Context Providers

**Issue:** Creating new objects on every render causes all context consumers to re-render.

#### `packages/frontend/src/ScreenController.tsx` (Lines 388-394)
```typescript
value={{
  userFeedback: this.userFeedback,
  changeScreen: this.changeScreen,
  screen: this.state.screen,
  addAndSelectAccount: this.addAndSelectAccount,
  smallScreenMode: this.state.smallScreenMode,
}}
```
**Fix:** Memoize the context value object.

#### `packages/frontend/src/contexts/ChatContext.tsx` (Lines 259-267)
```typescript
const value: ChatContextValue = {
  activeView,
  chatWithLinger,
  chatId,
  alternativeView,
  selectChat,
  setChatView,
  unselectChat,
}
```
**Fix:** Wrap in `useMemo` with appropriate dependencies.

#### `packages/frontend/src/contexts/RovingTabindex.tsx` (Lines 259-264)
**Fix:** Wrap provider value in `useMemo`.

#### `packages/frontend/src/contexts/ContextMenuContext.tsx` (Lines 41-43)
**Fix:** Wrap provider value in `useMemo`.

### 1.2 Inline Arrow Functions in JSX

**Issue:** Creates new function references on every render, causing child re-renders.

#### `packages/frontend/src/components/AccountListSidebar/AccountItem.tsx`
- Line 259: `onClick={() => onSelectAccount(accountId)}`
- Lines 261-262: `onMouseEnter` and `onMouseLeave` handlers

**Fix:** Use `useCallback` for event handlers.

#### `packages/frontend/src/components/chat/ChatListItemRow.tsx`
- Line 68: `onClick={onChatClick.bind(null, chatId)}`
- Lines 69-74: Inline `onContextMenu` handler

**Fix:** Memoize handlers with `useCallback`.

#### `packages/frontend/src/components/ContextMenu.tsx`
- Lines 379-391: Inline `onClick` handler
- Lines 392-398: Inline `onMouseOver` handler
- Lines 356-357: Inline ref callback

**Fix:** Extract handlers to `useCallback` hooks.

#### `packages/frontend/src/ScreenController.tsx`
- Line 325: `onDeleteAccount={this.onDeleteAccount.bind(this)}`
- Lines 417-420: Multiple `.bind(this)` calls

**Fix:** Bind methods in constructor or use arrow function class properties.

### 1.3 Missing Dependency Arrays in useEffect

#### `packages/frontend/src/components/ContextMenu.tsx`
- Line 218: `useLayoutEffect` missing dependency array
- Line 253: `useEffect` missing dependency array

#### `packages/frontend/src/contexts/KeybindingsContext.tsx`
- Line 66: `useEffect` missing dependency array

**Fix:** Add proper dependency arrays or `[]` for mount-only effects.

### 1.4 Store Subscription Creating New Bound Functions

#### `packages/frontend/src/stores/store.ts`
- Line 14: `return [state, StoreInstance.dispatch.bind(StoreInstance)]`
- Line 70: `return this.unsubscribe.bind(this, listener)`

**Fix:** Memoize bound functions or use stable references.

### 1.5 Array Recreation in Hook Arguments

#### `packages/frontend/src/components/AccountListSidebar/AccountItem.tsx` (Lines 95-166)
#### `packages/frontend/src/components/chat/ChatListItem.tsx` (Lines 177-187)

`useContextMenuWithActiveState([...])` receives a new array on every render.

**Fix:** Memoize the menu items array with `useMemo`.

---

## 2. N+1 Query Patterns

### 2.1 Critical: Loops with Sequential RPC Calls

#### `packages/frontend/src/experimental.ts` (Lines 38-47)
```typescript
async importContacts(contacts: [string, string][]) {
  for (const contact of contacts) {
    if (await BackendRemote.rpc.createContact(accountId, contact[0], contact[1]))
      // ...
  }
}
```
**Impact:** 1,000 contacts = 1,000 sequential RPC calls.
**Fix:** Batch contact creation or use `Promise.all()`.

#### `packages/frontend/src/components/DeepTreeEchoBot/DeltachatBotInterface.ts`
- Lines 62-69: Sequential account info lookups in loop
- Lines 156-169: Double loop - contact creation + addition (2 RPC calls per address)

**Fix:** Use `Promise.all()` for parallel execution.

#### `packages/frontend/src/components/message/MessageListAndComposer.tsx` (Lines 199-211)
```typescript
for (const file of sanitizedFileList) {
  const path = await writeTempFileFromFile(file)
  await sendMessage(accountId, chat.id, { file: path, ... })
}
```
**Fix:** Parallelize file uploads with `Promise.all()`.

#### `packages/frontend/src/components/composer/menuAttachment.tsx` (Lines 62-73)
Sequential file sending - same pattern as above.

#### `packages/frontend/src/system-integration/notifications.ts` (Lines 344-359)
Sequential notification display in loop.

#### `packages/frontend/src/components/AccountListSidebar/AccountItem.tsx` (Lines 329-331)
```typescript
for (const chatId of uniqueChatIds) {
  await EffectfulBackendActions.marknoticedChat(accountId, chatId)
}
```
**Fix:** Batch mark-as-read operations.

### 2.2 Cascading useEffect Data Fetches

#### `packages/frontend/src/components/dialogs/CreateChat/index.tsx` (Lines 95-99)
No caching - refetches on every dependency change.

#### `packages/frontend/src/components/dialogs/ViewGroup.tsx` (Lines 84-94)
Re-fetches all group contacts on any dependency change.

---

## 3. Inefficient Algorithms

### 3.1 O(n²) Patterns

#### `packages/frontend/src/components/chat/ChatList.tsx` (Lines 626-628) - **CRITICAL**
```typescript
const possibly_visible = cached_items.filter(
  chatId => chatListIdsRef.current.indexOf(chatId) !== -1
)
```
**Impact:** Runs in 'ChatlistItemChanged' event handler (hot path).
**Fix:** Convert `chatListIdsRef.current` to a Set for O(1) lookups.

#### `packages/frontend/src/components/dialogs/AddMember/AddMemberInnerDialog.tsx` (Lines 61-63)
```typescript
const contactIdsInGroup: number[] = contactIds.filter(contactId =>
  groupMembers.includes(contactId)
)
```
**Impact:** O(n*m) on every render.
**Fix:** Convert `groupMembers` to a Set.

#### `packages/frontend/src/components/contact/ContactList.tsx` (Lines 44-46)
```typescript
disabled = disabledContacts.indexOf(contact.id) !== -1
```
**Impact:** indexOf called for every contact in render loop.
**Fix:** Convert `disabledContacts` to a Set.

### 3.2 Repeated O(n) Searches in Hot Paths

#### `packages/frontend/src/components/chat/ChatList.tsx` (Lines 230, 277, 288)
```typescript
const selectedChatIndex = chatListIds.findIndex(
  chatId => chatId === selectedChatId
)
```
**Impact:** Same search repeated in keyboard event handlers.
**Fix:** Memoize the selected index or use a Map.

#### `packages/frontend/src/components/dialogs/CreateChat/index.tsx` (Lines 305-306)
```typescript
contactIds.indexOf(contactsAndExtraItems[startInd])
```
**Impact:** O(n) indexOf called for every virtual list scroll.
**Fix:** Build a `Map<contactId, index>` once.

### 3.3 includes() in Event Handlers

#### `packages/frontend/src/contexts/ChatContext.tsx` (Line 241)
```typescript
if (!chatWithLinger.contactIds.includes(contactId)) {
```
**Impact:** O(n) in ContactsChanged event listener (fires frequently).
**Fix:** Convert to Set for O(1) lookup.

#### `packages/frontend/src/components/dialogs/CreateChat/index.tsx` (Line 938)
```typescript
groupMembers.includes(id) ? removeGroupMember({ id }) : addGroupMember({ id })
```
**Impact:** O(n) on every member toggle.
**Fix:** Use a Set.

---

## 4. Memory Leaks

### 4.1 Critical: Global setInterval Never Cleared

#### `packages/frontend/src/components/conversations/Timestamp.tsx` (Lines 38-39) - **CRITICAL**
```typescript
window.addEventListener('focus', updateTimestamps)
setInterval(updateTimestamps, UPDATE_FREQUENCY)  // NEVER CLEARED
```
**Impact:** Interval runs forever, even when page is not visible.
**Fix:** Store interval ID and clear on cleanup, or use `requestAnimationFrame`.

### 4.2 Event Listener Binding Issue

#### `packages/frontend/src/components/chat/ProprioceptiveEmbodiment.ts` (Lines 106-113, 485-492) - **HIGH**
```typescript
// In initialize():
window.addEventListener('gamepadconnected', this.handleGamepadConnected.bind(this))

// In cleanup():
window.removeEventListener('gamepadconnected', this.handleGamepadConnected.bind(this))
// ^ Creates DIFFERENT function reference - listener never removed!
```
**Fix:** Store bound functions as class properties.

### 4.3 Unbounded Array Growth

#### `packages/frontend/src/components/chat/ProprioceptiveEmbodiment.ts` (Lines 24-26, 367, 384-385) - **HIGH**
```typescript
private trainingMemory: {...}[] = []

this.trainingMemory.push({...})  // Unbounded growth

if (this.trainingMemory.length > 1000) {
  this.trainingMemory.shift()  // O(n) operation!
}
```
**Fix:** Use a circular buffer or `splice(0, excessCount)` instead of repeated `shift()`.

### 4.4 setTimeout Without Cleanup Tracking

#### `packages/frontend/src/components/ConnectivityToast.tsx` (Lines 142-146)
```typescript
setTimeout(() => setTryConnectCooldown(true), 15000)  // No ID stored
setTimeout(() => maybeNetwork(), 100)  // No ID stored
```
**Impact:** Can't be cleared if component unmounts.
**Fix:** Store timeout IDs in refs and clear on unmount.

### 4.5 Debug Canvas Interval

#### `packages/frontend/src/debug-tools.ts` (Line 65)
Interval set in toggle but not properly cleaned up on all paths.

### 4.6 QrReader Scanning Loop

#### `packages/frontend/src/components/QrReader/index.tsx` (Lines 465-474)
Async loop with untracked `setTimeout` relies on flag that could be missed.

---

## 5. Recommendations

### Immediate Priority (Critical)

1. **Fix Timestamp.tsx global setInterval** - Running indefinitely consuming resources
2. **Fix ProprioceptiveEmbodiment event listeners** - Memory leak from non-removable listeners
3. **Fix ChatList.tsx O(n²) filter** - Performance bottleneck in hot path

### High Priority

4. **Convert arrays to Sets** for membership checks in:
   - `ChatList.tsx`
   - `AddMemberInnerDialog.tsx`
   - `ContactList.tsx`
   - `ChatContext.tsx`

5. **Batch RPC calls** - Replace sequential loops with `Promise.all()` in:
   - `experimental.ts`
   - `DeltachatBotInterface.ts`
   - `MessageListAndComposer.tsx`
   - `menuAttachment.tsx`

6. **Memoize context provider values** in:
   - `ScreenController.tsx`
   - `ChatContext.tsx`
   - `RovingTabindex.tsx`
   - `ContextMenuContext.tsx`

### Medium Priority

7. **Add useCallback** for inline event handlers
8. **Fix useEffect dependency arrays** in `ContextMenu.tsx` and `KeybindingsContext.tsx`
9. **Implement proper cleanup** for all setTimeout/setInterval calls
10. **Replace unbounded arrays** with circular buffers

### Code Quality

11. **Use Maps for index lookups** instead of repeated `indexOf`/`findIndex`
12. **Memoize expensive computations** that run on every render
13. **Ensure singleton cleanup methods** are called during app shutdown
