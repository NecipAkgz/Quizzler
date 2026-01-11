## 2024-05-22 - Missing Accessibility Labels
**Learning:** Standard UI components like ProgressBar often lack descriptive labels by default, making them confusing for screen reader users who only hear "Progress Bar, 0 percent".
**Action:** Always add `android:contentDescription` to visual-only indicators like ProgressBar to provide context (e.g., "Quiz Progress").
