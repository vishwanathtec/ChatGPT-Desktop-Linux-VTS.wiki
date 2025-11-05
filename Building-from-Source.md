<p align="center">
  <picture>
    <source srcset="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-symbol.svg" type="image/svg+xml">
    <img src="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-logo.png" alt="ChatGPT Desktop VTS Logo" width="90">
  </picture>
</p>

<h1 align="center">🏗️ Building from Source</h1>

<p align="center">
  <b>Developers can rebuild or customize ChatGPT Desktop (VTS Edition) manually from source.</b><br>
  Works across all major Linux distributions.
</p>

---

## ⚙️ Prerequisites
Ensure the following tools are installed before building:
```bash
sudo apt install git dpkg-dev rpm appimagetool
```

---

## 1️⃣ Clone the Repository
```bash
git clone https://github.com/vtsadmin/ChatGPT-Desktop-Linux-VTS.git
cd ChatGPT-Desktop-Linux-VTS/src
```

---

## 2️⃣ Build the AppImage
```bash
mkdir -p ChatGPT.AppDir/usr/{bin,share/icons}
cp chatgpt-launcher ChatGPT.AppDir/usr/bin/
cp chatgpt.desktop ChatGPT.AppDir/chatgpt.desktop
cp chatgpt-256.png ChatGPT.AppDir/usr/share/icons/chatgpt.png
appimagetool ChatGPT.AppDir
```

🟣 This creates a portable `ChatGPT_Desktop-x86_64.AppImage` you can run on any Linux system.

---

## 3️⃣ Build the `.deb` Package
```bash
mkdir -p chatgpt-desktop-deb/usr/{local/bin,share/icons,share/applications}
cp chatgpt-launcher chatgpt-desktop-deb/usr/local/bin/
cp chatgpt.desktop chatgpt-desktop-deb/usr/share/applications/
cp chatgpt-256.png chatgpt-desktop-deb/usr/share/icons/chatgpt.png
dpkg-deb --build chatgpt-desktop-deb
```

🟢 Output: `chatgpt-desktop-deb.deb`  
Install it via:
```bash
sudo apt install ./chatgpt-desktop-deb.deb
```

---

## 4️⃣ Build the `.rpm` Package
```bash
rpmbuild -ba packaging/chatgpt-desktop.spec
```

🔵 Output: `chatgpt-desktop-1.0-1.x86_64.rpm`  
Install it via:
```bash
sudo dnf install ./chatgpt-desktop-1.0-1.x86_64.rpm
```

---

## 5️⃣ Test Locally
Run the launcher directly:
```bash
./chatgpt-launcher
```

✅ The app should open ChatGPT inside your configured browser session.

---

### 🧠 Maintained by
**Vishwanath Tec Systems (VTS)**  
Open-source Linux software for privacy, simplicity, and performance.  
[🌐 Visit shrtx.in](https://shrtx.in)
