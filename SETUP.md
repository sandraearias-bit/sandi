# Setup

## Prerequisites

### Install Node.js on Windows

**Option A — Direct download:**

1. Download the LTS installer from https://nodejs.org
2. Run the `.msi` installer (keep default settings)
3. Restart your terminal

**Option B — Using winget (Windows 10/11):**

```powershell
winget install OpenJS.NodeJS.LTS
```

Restart your terminal after installation.

### Verify installation

```powershell
node -v   # Expected: v22.x
npm -v    # Expected: v10.x
```

## Getting Started

```bash
npm install
```

## Troubleshooting

### `RPC error -1: failed to ensure virtiofs mount: Plan9 mount failed: bad address`

This error occurs when the virtiofs filesystem (used by WSL2 and Docker Desktop to share files between Windows and the Linux VM) fails to mount. The Plan 9 protocol handles this host-to-guest file sharing, and "bad address" means an invalid memory address was passed during the mount operation.

**Fixes (try in order):**

1. **Restart WSL2**
   ```powershell
   wsl --shutdown
   ```
   Then reopen your terminal.

2. **Restart Docker Desktop** (if using Docker)
   Right-click the Docker icon in the system tray → Restart.

3. **Update the WSL2 kernel**
   ```powershell
   wsl --update
   ```

4. **Update Docker Desktop** to the latest version via Docker Desktop → Settings → Software updates.

5. **Switch the file sharing backend** in Docker Desktop:
   Settings → Resources → File sharing → toggle between **virtiofs** and **gRPC-FUSE**, then apply and restart.

6. **Check your project path** — avoid special characters, deeply nested paths with spaces, or broken symlinks.

7. **Re-register your WSL2 distro** as a last resort:
   ```powershell
   wsl --unregister <DistroName>
   ```
   Then reinstall the distribution from the Microsoft Store.
