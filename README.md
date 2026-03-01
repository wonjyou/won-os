# WON OS v1.0

A single-file interactive portfolio for **Won J. You** built as a retro MS-DOS terminal experience. No frameworks. Pure HTML, CSS, and JavaScript.

---

## Preview

Boot into a simulated DOS environment, navigate sections with keyboard commands or mouse clicks, and discover easter eggs hidden in the filesystem.

---

## Features

- **Animated boot sequence** — fake kernel init with staggered line delays
- **ASCII name banner** — retro 90s-style animation: block noise → symbol noise → column-by-column scan resolve
- **Command system** — type commands or click the nav menu to navigate
- **Typing animations** — char-by-char for headers, line-by-line for body text
- **Hover scramble effect** — menu items cycle random terminal characters before resolving
- **Command history** — Up/Down arrow keys cycle through previous commands
- **Theme toggle** — switch between green phosphor and amber phosphor display
- **CRT effects** — scanline overlay, subtle flicker animation
- **Profile photo** — rendered with a theme-aware phosphor filter
- **Mobile support** — hidden input captures soft keyboard; tap anywhere to focus
- **Easter eggs** — `vision` and `mentor` commands unlock classified content

---

## Usage

Open `index.html` directly in any modern browser. No build step, no dependencies, no server required.

```
open index.html
```

---

## Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `home` | `h` | Home section |
| `about` | `a` | About section |
| `experience` | `e` | Experience section |
| `contact` | `c` | Contact section |
| `help` | `?` | List all commands |
| `clear` | `cls` | Clear the terminal |
| `dir` | — | List available files |
| `theme` | — | Toggle green ↔ amber |
| `vision` | — | [CLASSIFIED] |
| `mentor` | — | [CLASSIFIED] |

All commands are case-insensitive.

---

## File Structure

```
dos ui/
├── index.html          # Entire application — HTML, CSS, and JS in one file
├── profile-popout.jpg  # Profile photo (rendered with phosphor filter)
└── README.md
```

---

## Customization

All content lives in the JavaScript section at the bottom of `index.html`. Each section is a self-contained async function:

- `showHome()` — hero copy and tagline
- `showAbout()` — biography, philosophy, profile photo
- `showExperience()` — clients, teaching, expertise
- `showContact()` — connection details
- `showVision()` / `showMentor()` — easter egg content

Colors are controlled by two CSS variables:

```css
--green: #00FF00;
--amber: #FFB000;
```

---

## Stack

- **HTML/CSS/JS** — zero dependencies, zero build tooling
- **VT323** — Google Fonts monospace for authentic terminal rendering
- **CSS custom properties** — for theme switching
- **Async/await** — drives all typing and animation timing
