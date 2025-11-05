<p align="center">
  <picture>
    <source srcset="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-symbol.svg" type="image/svg+xml">
    <img src="https://raw.githubusercontent.com/vtsadmin/ChatGPT-Desktop-Linux-VTS/main/assets/chatgpt-vts-logo.png" alt="ChatGPT Desktop VTS Logo" width="90">
  </picture>
</p>

<h1 align="center">🔍 Frequently Asked Questions</h1>

---

### 💭 ChatGPT doesn’t open — why?
Ensure you have **Chrome**, **Chromium**, or **Brave** installed.  
If using Flatpak browsers, set the `$BROWSER` environment variable manually:
```bash
export BROWSER=brave
```

💡 You can also verify your system’s default browser using:
```bash
xdg-settings get default-web-browser
```

---

### 🧱 AppImage won’t run
Make it executable:
```bash
chmod +x ChatGPT_Desktop-x86_64.AppImage
```
Then run it directly:
```bash
./ChatGPT_Desktop-x86_64.AppImage
```

If you see a permission denied error, ensure you’re not on a read-only filesystem.

---

### ⚙️ The app opens blank
Install required GTK WebKit libraries:
```bash
sudo apt install libwebkit2gtk-4.1-0
```

On Fedora or RHEL:
```bash
sudo dnf install webkit2gtk4.1
```

---

### 🔒 Does it store credentials?
No. It uses your **existing browser session securely** via your local profile — no API keys or tokens are stored or transmitted.

You can safely log out or clear cookies directly in your browser to reset the session.

---

### 🎨 Can I change the icon or branding?
Yes.  
Replace the file:
```
src/chatgpt-vts-symbol.svg
```
before packaging, then rebuild using your custom assets.

---

### 🧠 Maintained by
**Vishwanath Tec Systems (VTS)**  
Open-source Linux software for privacy, simplicity, and performance.  
[🌐 Visit shrtx.in](https://shrtx.in)
