## 2024-05-23 - [State Restoration is Key UX]
**Learning:** Users find it extremely frustrating when an app resets its state (like quiz progress) simply because they rotated their device. State restoration is not just a technical requirement but a core UX expectation.
**Action:** Always verify `onSaveInstanceState` and restoration logic in `onCreate` for any stateful screen.
