## 2024-10-24 - Manual State Management Risks
**Learning:** Manual saving/restoring of UI state (like question index) without comprehensive restoration (restoring index but not updating the dependent UI/vars) leads to disorienting user experiences on rotation.
**Action:** When implementing `onSaveInstanceState`, always ensure all dependent state variables (like current question text, progress bar) are re-derived and explicitly set in `onCreate` or `onRestoreInstanceState`.

## 2024-10-24 - Tactile Feedback for Core Interactions
**Learning:** Adding haptic feedback to primary game actions (True/False buttons) significantly increases the perceived responsiveness and "game feel" of the application.
**Action:** Use `View.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)` for primary binary choices in game-like interfaces.
