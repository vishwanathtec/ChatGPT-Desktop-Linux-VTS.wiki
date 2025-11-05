<p align="center">
  <picture>
    <source srcset="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-symbol.svg" type="image/svg+xml">
    <img src="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-logo.png" alt="ChatGPT Desktop VTS Logo" width="90">
  </picture>
</p>

<h1 align="center">📦 Packaging Overview</h1>

<p align="center">
  <b>ChatGPT Desktop (VTS Edition)</b> is distributed in three portable formats for wide Linux compatibility.
</p>

---

## 📦 Supported Formats

| Format | Target Distribution | Description |
|--------|---------------------|--------------|
| `.deb` | Ubuntu, Debian, Mint | Native APT package |
| `.rpm` | Fedora, RHEL, CentOS | DNF/YUM compatible |
| `.AppImage` | Universal | Portable, no root required |

Each format is built and uploaded automatically during the release process.

---

## 📁 Folder Layout
```
packaging/
├── chatgpt-desktop-1.0.0.deb
├── chatgpt-desktop-1.0-1.x86_64.rpm
└── ChatGPT_Desktop-x86_64.AppImage
```

🗂️ All build artifacts are generated into the `packaging/` directory before uploading to GitHub Releases.

---

## ⚙️ Build Script

The included `release-upload.sh` automates version tagging and release uploads:
```bash
./release-upload.sh
```
This script performs the following tasks automatically:

1. Reads the version number from `.version`
2. Builds `.deb`, `.rpm`, and `.AppImage` packages
3. Creates a new **GitHub Release**
4. Uploads all build artifacts
5. Increments version number for next release

---

## 🧩 Example Workflow
To manually trigger a build and upload process:

```bash
bash packaging/release-upload.sh
```

Once complete, visit:
```
https://github.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/releases/latest
```
to view or download the latest packaged builds.

---

### 🧠 Maintained by
**Vishwanath Tec Systems (VTS)**  
Focused on open-source Linux software for privacy, simplicity, and performance.  
[🌐 Visit shrtx.in](https://shrtx.in)
