# 🔍 Frequently Asked Questions

### 💭 ChatGPT doesn’t open — why?
Ensure you have Chrome, Chromium, or Brave installed.  
If using Flatpak browsers, set `$BROWSER` environment variable manually.

---

### 🧱 AppImage won’t run
Make it executable:
```bash
chmod +x ChatGPT_Desktop-x86_64.AppImage
```

---

### ⚙️ The app opens blank
Install required GTK WebKit libraries:
```bash
sudo apt install libwebkit2gtk-4.1-0
```

---

### 🔒 Does it store credentials?
No. It uses your existing browser session securely via your local profile — no API keys or tokens.

---

### 🎨 Can I change the icon or branding?
Yes, replace the file `src/chatgpt-vts-symbol.svg` before packaging.
