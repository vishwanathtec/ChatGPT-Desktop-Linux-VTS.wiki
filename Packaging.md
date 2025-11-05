
# 📦 Packaging Overview

ChatGPT Desktop is packaged in three portable formats.

| Format | Target Distribution | Description |
|--------|---------------------|--------------|
| `.deb` | Ubuntu, Debian, Mint | Native APT package |
| `.rpm` | Fedora, RHEL, CentOS | DNF/YUM compatible |
| `.AppImage` | Universal | Portable, no root required |

---

### 📁 Folder Layout
```
packaging/
├── chatgpt-desktop-1.0.0.deb
├── chatgpt-desktop-1.0-1.x86_64.rpm
└── ChatGPT_Desktop-x86_64.AppImage
```

---

### ⚙️ Build Script
The included `release-upload.sh` automates version tagging and release upload:
```bash
./release-upload.sh
```
This script:
1. Reads version from `.version`
2. Creates a new GitHub release
3. Uploads `.deb`, `.rpm`, and `.AppImage` artifacts
4. Increments version number
