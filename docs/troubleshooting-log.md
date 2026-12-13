# Troubleshooting Log

## 2026-12-13 - GitHub CLI login on WSL2
- **Problem:** `gh auth login` could not open a browser from Ubuntu on WSL2.
- **Fix:** Opened the login URL manually in the Windows browser and entered the one-time code.
- **Verification:** `gh auth status` showed a successful login as NadiaThaer.
