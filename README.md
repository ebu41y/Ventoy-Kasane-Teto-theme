<div align="center">

# ❯ Kasane Teto // Hyprland Rice for Ventoy

**Minimalist Linux (Hyprland / Waybar) inspired GRUB2 theme for Ventoy featuring Kasane Teto aesthetics.**

![Ventoy](https://shields.io)
![License](https://shields.io)

</div>

---

## ✨ Features

* **Hyprland & Waybar Aesthetic:** Dark semi-transparent boot menu with rounded corners and soft crimson neon borders (`#e62e5c`).
* **Custom Status Labels:** Features `[ KASANE TETO // ARCH-0401 ]` header, `>> ISO_SELECT` indicator, and system status bar (`UEFI/LEGACY | RAM: OK`).
* **Styled Scrollbar & Selection:** Custom 9-slice PNG assets for smooth menu borders, highlighted ISO selection, and matching crimson scrollbar.
* **High Contrast Controls:** Clean mint-cyan keybind hints at the bottom (`#00ffcc`) and terminal-style auto-boot progress bar.
* **Full HD Ready:** Configured out of the box for `1920x1080` resolution (easily adjustable for 2K or laptop screens).

---

## 📸 Preview
<img width="1919" height="944" alt="изображение" src="https://github.com/user-attachments/assets/e472eb2c-8a67-4819-9393-a8112326c5e9" />


---

## 📁 Repository Structure

```text
ventoy/
├── ventoy.json
└── themes/
    └── kasane-teto/
        ├── theme.txt
        ├── background.png
        ├── bar_bg.png
        ├── menu_c.png
        ├── menu_e.png
        ├── menu_n.png
        ├── menu_ne.png
        ├── menu_nw.png
        ├── menu_s.png
        ├── menu_se.png
        ├── menu_sw.png
        ├── menu_w.png
        ├── select_c.png
        ├── select_e.png
        ├── select_n.png
        ├── select_s.png
        ├── select_w.png
        ├── slider_c.png
        ├── slider_n.png
        └── slider_s.png
```


---

## 📥 Installation

1. Format your USB drive with [Ventoy](https://ventoy.net).
2. Download or clone this repository.
3. Copy the **`ventoy`** folder (`ventoy.json` and `themes/kasane-teto/`) directly into the **root directory** of your Ventoy USB partition (where your `.iso` files are stored).
4. *(Optional)* To use your own wallpaper, replace `background.png` with any `1920x1080` PNG image.
5. Reboot your PC from the USB drive (or test it via VirtualBox / QEMU) and enjoy!

---

## ⚙️ Screen Resolution Setup

If your monitor is not `1920x1080`, open `ventoy/ventoy.json` and change `"gfxmode"` to match your screen (e.g., `"2560x1440"` or `"1366x768"`):

```json
{
    "theme": {
        "file": "/ventoy/themes/kasane-teto/theme.txt",
        "gfxmode": "1920x1080",
        "display_mode": "GUI",
        "ventoy_left": "5%",
        "ventoy_top": "95%",
        "ventoy_color": "#ff85a6"
    }
}
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
