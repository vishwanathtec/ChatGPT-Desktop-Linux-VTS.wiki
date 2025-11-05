<p align="center">
  <picture>
    <source srcset="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-symbol.svg" type="image/svg+xml">
    <img src="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-logo.png" alt="ChatGPT Desktop VTS Logo" width="90">
  </picture>
</p>

<h1 align="center">🧩 Installation Guide</h1>

<p align="center">
  <b>Follow these instructions to install <i>ChatGPT Desktop (VTS Edition)</i> on your preferred Linux distribution.</b>
</p>

---

## 🟢 Debian / Ubuntu (.deb)
```bash
sudo apt install ./chatgpt-desktop-deb.deb
# Then launch via: Super → "ChatGPT Desktop"
```

💡 You can also right-click the downloaded `.deb` file and install it via your software center.

---

## 🔵 Fedora / RHEL (.rpm)
```bash
sudo dnf install ./chatgpt-desktop-1.0-1.x86_64.rpm
# Launch from Activities or Application Menu
```

---

## 🟣 AppImage (Portable)
```bash
chmod +x ChatGPT_Desktop-x86_64.AppImage
./ChatGPT_Desktop-x86_64.AppImage
```

🟪 No root required. Simply make the file executable and run it.

---

## 💡 System Requirements
- Linux x86_64 (64-bit)
- Chrome / Chromium / Brave installed
- GTK+3 and WebKit2GTK runtime libraries

To install dependencies manually (Debian/Ubuntu):
```bash
sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0
```

---

## ✅ Optional (Add to Favorites)
After installation, open your system’s application menu → right-click **ChatGPT Desktop** → “Add to Favorites”.

To launch from the terminal:
```bash
chatgpt-desktop
```

---

### 🧠 Maintained by
**Vishwanath Tec Systems (VTS)**  
Open-source Linux software for privacy, simplicity, and performance.  
[🌐 Visit shrtx.in](https://shrtx.in)
