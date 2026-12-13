# Troubleshooting Log

## 2026-12-13 - GitHub CLI login on WSL2
- **Problem:** `gh auth login` could not open a browser from Ubuntu on WSL2.
- **Fix:** Opened the login URL manually in the Windows browser and entered the one-time code.
- **Verification:** `gh auth status` showed a successful login as NadiaThaer.

## 2026-12-14 - Docker permission denied on WSL2
- **Problem:** `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`.
- **Cause:** The Ubuntu user was not in the `docker` group.
- **Fix:** `sudo usermod -aG docker $USER`, then restarted the WSL session.

## 2026-12-14 - Docker credential helper `exec format error`
- **Problem:** `fork/exec /usr/bin/docker-credential-desktop.exe: exec format error`.
- **Cause:** `~/.docker/config.json` referenced the Windows credential helper (`credsStore`), which cannot run from WSL2 Ubuntu.
- **Fix:** Backed up the file and removed `credsStore` (only public images are pulled).
- **Verification:** `docker run hello-world` succeeded.
