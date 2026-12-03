# ⚡ YTFZF PASTEL BANNER
> **⚡ RAW INTERFACE // postsonde·**<br>
> ### 🌸 HORIZONTALLY CENTERED PINK-RED PASTEL ASCII LAUNCHER FOR `ytfzf`.

![ytfzf Pastel Banner Preview](screenshot_ytfzf.png)

- **The Signal:** No bloated browser tabs. Pure terminal YouTube browsing wrapped in custom pastel ANSI art. 🤖
- **The Layout:** Dynamically calculates terminal width (`tput cols`) to center the 74-column ASCII banner on any screen size.
- **The Launch:** Fires up `ytfzf` in full-height reverse `fzf` layout with thumbnails enabled (`-t`) after a 1.2s boot splash. ⚡

## 🖥️ Command & Alias

| Alias | Executes | Description |
| :--- | :--- | :--- |
| **`yt`** | `FZF_DEFAULT_OPTS="--height=100% --layout=reverse" command ytfzf --pages=3 -t` | Clears terminal, renders centered pink-red pastel banner & launches `ytfzf` |

## 🚀 Quick Install

### One-Liner (via `curl`)
![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)
```bash
curl -fsSL https://github.com/postsonde/ytfzf-banner//main/install_ytfzf_banner.sh | bash && source ~/.bashrc
```

### Manual Install

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)
```bash
git clone https://github.com/postsonde/ytfzf-banner/main/install_ytfzf_banner.sh
cd ytfzf-banner
chmod +x install_ytfzf_banner.sh
./install_ytfzf_banner.sh
source ~/.bashrc
```

Run it with:

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)
```bash
yt
```

## ⚙️ Requirements

- `bash` (Debian / Linux)
- [`ytfzf`](https://github.com) + `fzf` + `mpv` / `yt-dlp`

---
*Built on Linux by [@postsonde](https://postsonde.github.io) — Trust the code, not the pixels.* 🧛‍♂️

---

<p align="center"><code>Status: Active | postsonde.github.io | License: GNU GPLv3 | Simulated Gemini/Web Hybrid</code></p>
