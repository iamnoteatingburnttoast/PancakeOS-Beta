# How to Use PancakeOS 10 Beta (Only Tablet and Desktop)

## 1. Boot & Login (Lock Screen)
1. When first opened, the system runs the **PancakeOS 10** boot sequence and transitions directly to the **Lock Screen**.
2. Under the **`tester`** account, enter the password **`not4you`** and press **Enter** (or click the arrow button) to unlock the Desktop.

---

## 2. Desktop Navigation, Menu Bar & Dock
* **Power Menu (Top-Left Corner):** Click the Power icon to access **Restart**, **Shut Down**, **Sleep**, **Recovery**, **Reset NVRAM**, and **Safe Mode**.
* **Spotlight Search (Magnifying Glass Icon):** Quickly search and launch any application.
* **Control Center (Sliders Icon):** Toggle between **Light Mode** and **Dark Mode**, cycle wallpaper colors, and adjust **Display Brightness**.
* **Dock (Bottom):** Click any app icon to open its window. Drag a window's title bar to reposition it, or use the red, yellow, and green buttons in the top-left corner of a window to close, minimize, or zoom.

---

## 3. Core Applications
* **Finder:** Browse the system directory hierarchy inside **`/PanStorage`** (`System`, `Library`, `Applications`, `Users/tester`, `bin`, `etc`). Toggle **Show Hidden** to reveal dotfiles such as `.zshrc` and `.nvram.plist`, and click any file to inspect its contents in the bottom preview pane.
* **Install:** Install **`.dmg`**, **`.pkg`**, or **`.exe`** application packages from the ready-to-install list, by entering a custom package filename, or by selecting a local file from your device. Installed apps are automatically registered under `/PanStorage/Applications`.
* **Tweaks:**
  * **Fake Incoming Call:** Enter a custom phone number or caller name to trigger a live incoming call banner.
  * **Fake Incoming Message:** Send a custom incoming SMS/iMessage from an unknown number directly into **Messages**.
  * **Fake Sending AirDrop:** Simulate receiving an AirDrop transfer with a custom filename and sender name.
  * **Verbose Mode (`-v`):** Enable Verbose Mode and click **Restart Now** to view kernel boot logs during startup.
  * **Fake BSOD & Fake Update:** Trigger a simulated blue screen error or system update screen.
* **System Settings:** Change the **Pancake Hero Wallpaper** glow color (Red, Blue, Green, Yellow, Orange, Purple, Pink, Gray), switch Light/Dark appearance, or lock the screen.
* **TikTok:** Navigate up and down through the **10-Slide PancakeOS Tips** series to explore built-in shortcuts and features.
* **Terminal:** Run shell commands such as `help`, `neofetch`, `whoami`, `uname`, and `clear`.

---

## 4. Recovery Mode & PanStorage
1. Open the **Power Menu (top-left corner) -> Recovery**.
2. **Disk Utility — Erase PanStorage:** Wipes the operating system from `PanStorage`. Restarting without reinstalling displays the blinking **Pancake Question Mark (`?`)** startup error screen (click anywhere on that screen to return to Recovery).
3. **Reinstall PancakeOS 10:** Launches the 4-step installation assistant to restore PancakeOS 10 onto `PanStorage` and automatically reboots the system.
