## 2024-05-22 - State Restoration & Rotation
**Learning:** Android State Restoration requires explicit handling of all UI components, not just text. Relative updates (like `incrementProgressBy`) are dangerous during restoration; use absolute values (`setProgress`) derived from state to ensure consistency after rotation or restart.
**Action:** Always derive UI state from a single source of truth (index) during `onCreate` or restoration steps.
