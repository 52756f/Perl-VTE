# Embedded Terminal – A Tabbed GTK3 Terminal Emulator in Perl

![Perl](https://img.shields.io/badge/Perl-5.30%2B-blue?logo=perl&logoColor=white)
![GTK3](https://img.shields.io/badge/GTK3-3.x-orange)
![VTE](https://img.shields.io/badge/VTE-2.91%2B-green)

**Embedded Terminal** is a lightweight, tabbed terminal emulator built with Perl, using the **GTK3** GUI toolkit and the **VTE (Virtual Terminal Emulator)** widget. It provides a native desktop application experience with familiar keyboard shortcuts, context menus, tab management, and optional terminal splitting—ideal for developers and power users who prefer Perl-based tools or need embeddable terminal functionality.

---

## ✨ Features

- **Tabbed interface** with close confirmation and drag-to-reorder support  
- **Horizontal & vertical terminal splitting** (via menu or keyboard shortcuts)  
- Full **copy/paste** support (including auto-copy of selected text)  
- **Right-click context menu** for quick clipboard operations  
- **Customizable monospace font** (`Noto Sans Mono SemiBold` by default)  
- **Window icon support** (loads `icon.png` from script directory)  
- Tracks and displays the **last executed command** in the window title  
- Clean, minimal UI with **Cinnamon/Debian-compatible theming**

---

## ⚙️ Requirements

- Perl 5.30 or newer
- GTK3 Perl bindings: `libgtk3-perl`
- VTE GObject Introspection: `gir1.2-vte-2.91` (or equivalent)
- `libglib-object-introspection-perl`
- A UTF-8 capable desktop environment (e.g., **Cinnamon on Debian**)

> 💡 On Debian/Ubuntu:
> ```bash
> sudo apt install libgtk3-perl gir1.2-vte-2.91 libglib-object-introspection-perl
> ```

---

## 🚀 Quick Start

1. **Clone or download** this repository.
2. Place an optional `icon.png` in the same directory (for window icon).
3. Make the script executable:
   ```bash
   chmod +x embedded-terminal.pl
   ```
4. Run it:
   ```bash
   ./embedded-terminal.pl
   ```

---

## ⌨️ Keyboard Shortcuts

| Shortcut              | Action                     |
|-----------------------|----------------------------|
| `Ctrl + T`            | New terminal tab           |
| `Ctrl + Q`            | Quit application           |
| `Ctrl + Shift + H`    | Horizontal terminal split  |
| `Ctrl + Shift + W`    | Vertical terminal split    |
| `Ctrl + Shift + C`    | Copy selection             |
| `Ctrl + Shift + V`    | Paste from clipboard       |

> Right-click anywhere in a terminal to open the **Copy/Paste context menu**.

---

## 📁 Project Structure

- `embedded-terminal.pl` — Main application script  
- `menu.pm` — External Perl module for menu bar creation (required)  
- `icon.png` *(optional)* — Custom window icon (128×128 recommended)

> 🔔 Ensure `menu.pm` is in the same directory as the main script.

---

## 🛠 Customization

- **Font**: Modify `FONT_FAMILY` and `FONT_SIZE` constants in the script.
- **Behavior**: Adjust terminal spawning (currently uses `$SHELL` or `/bin/bash`).
- **UI**: Tweak spacing, colors, or tab behavior by editing the GTK3 layout code.

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙌 Contributing

Bug reports, feature requests, and pull requests are welcome! Please open an issue or submit a PR on GitHub.

---

> Made with ❤️ in Perl — for terminal lovers who value simplicity and control.# Perl-VTE
