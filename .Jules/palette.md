## 2024-05-23 - State Restoration & Haptic Feedback
**Learning:** Users lose context immediately if the app resets on rotation. Correctly restoring state (`savedInstanceState`) is a fundamental UX requirement, not just a "nice to have". Also, adding haptic feedback to primary action buttons provides a subtle but effective confirmation of user input.
**Action:** Always verify `onSaveInstanceState` logic by simulating configuration changes (mental walkthrough or testing). Add `performHapticFeedback` to key interaction points like answer buttons.
