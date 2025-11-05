# 🏗️ Building from Source

Developers can rebuild or customize ChatGPT Desktop manually.

---

### 1️⃣ Clone the repository
```bash
git clone https://github.com/vtsadmin/ChatGPT-Desktop-Linux-VTS.git
cd ChatGPT-Desktop-Linux-VTS/src
```

---

### 2️⃣ Build the AppImage
```bash
mkdir -p ChatGPT.AppDir/usr/{bin,share/icons}
cp chatgpt-launcher ChatGPT.AppDir/usr/bin/
cp chatgpt.desktop ChatGPT.AppDir/chatgpt.desktop
cp chatgpt-256.png ChatGPT.AppDir/usr/share/icons/chatgpt.png
appimagetool ChatGPT.AppDir
```

---

### 3️⃣ Build the .deb Package
```bash
mkdir -p chatgpt-desktop-deb/usr/{local/bin,share/icons,share/applications}
cp chatgpt-launcher chatgpt-desktop-deb/usr/local/bin/
cp chatgpt.desktop chatgpt-desktop-deb/usr/share/applications/
cp chatgpt-256.png chatgpt-desktop-deb/usr/share/icons/chatgpt.png
dpkg-deb --build chatgpt-desktop-deb
```

---

### 4️⃣ Build the .rpm Package
```bash
rpmbuild -ba packaging/chatgpt-desktop.spec
```

---

### 5️⃣ Test locally
Run the binary:
```bash
./chatgpt-launcher
```
