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
