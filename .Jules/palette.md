## 2024-05-23 - Dynamic Text Announcements
**Learning:** For dynamic text updates (like quiz questions) that don't change focus, screen reader users often miss the update.
**Action:** Use `android:accessibilityLiveRegion="polite"` on the TextView to ensure the new content is announced automatically without moving focus.
