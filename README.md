# Nindo Chronicles: A Naruto Shippuden Fan Zine

**Nindo Chronicles** is an immersive, single‑page, fan‑made Naruto Shippuden “zine” experience.
It combines cinematic video sections, animated character cards, voice lines, and interactive UI to celebrate Naruto’s journey from outcast to hero.

> ⚠️ This is a fan project for personal/educational use. All characters, images, and audio belong to their respective copyright holders.

---

## Live Demo

https://naitik615.github.io/naruto-zine/

---

## Features

- **Intro cinematic overlay**
  - Fullscreen intro video that plays on click.
  - Loading spinner while the intro loads.
  - Smooth fade‑out into the main site.
  - Background music starts after the intro.

- **Cinematic hero section**
  - Looping background hero video with dark overlay for readability.
  - Japanese title typography (`忍道年代記`) with animated gradient & glow.
  - Subheading and description summarizing Naruto’s core journey.
  - Scroll indicator with subtle animation.

- **“From Boy to Legend” journey section**
  - Background looping video with an overlay.
  - Short narrative text highlighting Naruto’s growth.

- **Meet the Shinobi (character gallery)**
  - Flip‑card UI for major characters (Naruto, Sasuke, Sakura, Kakashi, Itachi, Gaara).
  - **Front:** character image and name.
  - **Back:** iconic quote, short bio, and an **audio voice line** that plays when the card flips.
  - Only one voice line plays at a time; audio stops when the card is flipped back.

- **Akatsuki Files (horizontal scroll gallery)**
  - Horizontally scrollable strip of Akatsuki members.
  - Drag‑to‑scroll interaction with cursor feedback.
  - Each card shows:
    - Character image and rank (e.g., Leader, S‑Rank).
    - Partner / role.
    - Short description.

- **Legendary Arcs (timeline with pop‑ups)**
  - Central vertical timeline of key arcs:
    - Kazekage Rescue  
    - Sasuke Retrieval  
    - Pain’s Assault  
    - Fourth Ninja War  
    - Final Valley Battle
  - Clicking a timeline item opens a **popup** with:
    - Arc image (derived from the arc title, e.g. `images/arcs/kazekage-rescue.jpg`).
    - Title and description text.
  - Popup includes:
    - Close button.
    - Click‑outside‑to‑close.
    - Fallback placeholder image if the specific arc image fails to load.

- **Iconic Quotes section**
  - Background looping video with dark overlays.
  - Grid of quote cards for iconic lines (Naruto, Obito, Kakashi).
  - **Typewriter effect**:
    - Quotes initially store their text.
    - As each quote enters the viewport, text is re‑typed letter by letter using an IntersectionObserver.

- **End animation / “more coming soon” section**
  - Fullscreen end GIF/animation.
  - Side text promising additional content.

- **Global animations and enhancements**
  - [AOS](https://michalsnik.github.io/aos/) used for scroll‑based animations on most sections.
  - Smooth scrolling for internal anchor links.
  - Basic parallax effect on the hero section background.
  - Styled loading spinner for initial load.
  - Responsive layout tweaks via media queries for smaller screens.

---

## Tech Stack

- **Frontend**
  - HTML5
  - CSS3 (custom properties, gradients, media queries)
  - Vanilla JavaScript (no frameworks)
- **Libraries / CDNs**
  - Google Fonts (`Bebas Neue`, `Poppins`)
  - AOS (Animate On Scroll)
  - Font Awesome (icons)
- **(Optional) Backend**
  - `package.json` defines a minimal Node setup with a `server.js` entry, using:
    - `http`
    - `fs`
    - `path`  
  - The site itself can also be served as static files (no backend logic required).

---

## Project Structure

Approximate structure of the main files:

```text
naruto-zine/
├── index.html        # Main single-page application
├── style.css         # All styling for layout, animations, and components
├── script.js         # All interactivity and effects
├── package.json      # Basic Node project metadata and start script
├── images/
│   ├── intro-sequence.mp4
│   ├── hero-video.mp4
│   ├── journey-video.mp4
│   ├── quotes-video.mp4
│   ├── end-animation.gif
│   ├── shinobi/
│   │   ├── Naruto.jpg
│   │   ├── Sasuke.jpg
│   │   ├── Sakura.jpg
│   │   ├── Kakashi.jpg
│   │   ├── Itachi.jpg
│   │   └── Gaara.jpg
│   ├── akatsuki/
│   │   ├── Itachi.jpg
│   │   ├── Pain.jpg
│   │   ├── Deidara.jpg
│   │   ├── Sasori.jpg
│   │   ├── Hidan.jpg
│   │   ├── Kakuzu.jpg
│   │   ├── Kisame.jpg
│   │   └── Zetsu.jpg
│   └── arcs/
│       ├── kazekage-rescue.jpg
│       ├── sasuke-retrieval.jpg
│       ├── pains-assault.jpg
│       ├── fourth-ninja-war.jpg
│       └── final-valley-battle.jpg
└── audio/
    ├── background-music.mp3
    └── voices/
        ├── naruto-quote.mp3
        ├── sasuke-quote.mp3
        ├── sakura-quote.mp3
        ├── kakashi-quote.mp3
        ├── itachi-quote.mp3
        └── gaara-quote.mp3
```

> Note: Some assets/paths above are inferred from the HTML and JS; ensure your actual folder names match what `index.html` and `script.js` use.

---

## How It Works (Key Implementation Details)

- **Intro flow**
  - On `DOMContentLoaded`:
    - A loading overlay is shown.
    - Scrolling is disabled and page is reset to the top.
    - User clicks the intro overlay to start the video (`#introVideo`).
  - When the intro ends (or errors):
    - Intro overlay fades out and is removed.
    - Main content is revealed (`.main-content.visible`).
    - Background music (`#bgMusic`) starts (volume set to 0.5).
    - Scrolling is re‑enabled.

- **Hero and auto‑scroll**
  - Hero background video runs at slower speed (`playbackRate = 0.5`).
  - After ~9 seconds, the page automatically smooth‑scrolls to the `.journey` section.

- **AOS animations**
  - `AOS.init({ duration: 1000, once: true, offset: 100, easing: 'ease-in-out' })` in `script.js`.
  - Sections and cards include `data-aos` attributes (`fade-up`, `flip-left`, etc.).

- **Quotes typewriter**
  - On load, each `.quote-text` element’s text is stored in `data-text` and then cleared.
  - When the element intersects (50% visible), `typeWriter` re‑adds the text character by character.

- **Shinobi voice quotes**
  - Each `.shinobi-card`:
    - Has an `.audio.voice-quote` element.
    - Clicking toggles a “flipped” logical state and plays/pauses its audio.
    - Only one audio can play at a time (others are stopped and reset).

- **Akatsuki horizontal gallery**
  - Uses `mousedown`, `mousemove`, `mouseup`, and `mouseleave` to implement drag‑to‑scroll.
  - Cursor switches between `grab` and `grabbing`.

- **Arc popup images**
  - Clicking a `.timeline-item`:
    - Gets `<h3>` title, `<p>` description.
    - Derives file name like:
      - lowercased title
      - apostrophes removed
      - spaces -> hyphens
      - non alphanumeric stripped
    - Example: `"Kazekage Rescue"` → `images/arcs/kazekage-rescue.jpg`.
  - If image fails to load, falls back to `images/placeholder.jpg`.

---

## Getting Started

### Prerequisites

You can run this as a purely static site, or via Node:

- **Static option (recommended for simple hosting):**
  - Any static file server, or even just open `index.html` in a modern browser (Chrome, Firefox, Edge).

- **Node option (if you have a `server.js`):**
  - Node.js (v14+ recommended).

### Run as a static site

1. Place the project folder on any static hosting (GitHub Pages, Netlify, Vercel, etc.), or
2. Open `index.html` directly in your browser.
3. Ensure relative paths for `images/` and `audio/` are correct.

### Run with Node (optional, if `server.js` exists)

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the server:

   ```bash
   npm start
   ```

3. Open the URL printed by the server (commonly `http://localhost:3000` or similar).

---

## Customization

- **Change theme colors:**  
  Modify CSS variables in `style.css` under `:root`:
  - `--naruto-orange`
  - `--leaf-green`
  - `--akatsuki-red`
  - etc.

- **Add / change characters:**  
  In the “Meet the Shinobi” section of `index.html`:
  - Duplicate a `.shinobi-card` block.
  - Update image path, name, quote, bio, and audio source.

- **Add more arcs:**  
  In the “Legendary Arcs” section:
  - Add a new `.timeline-item` with `<h3>` title and `<p>` description.
  - Add a matching image to `images/arcs/` with the derived name.

- **Update quotes:**  
  Inside the “Iconic Quotes” section:
  - Edit the `.quote-text` and `.quote-author` content.
  - The typewriter effect automatically adapts.

---

## Credits & Disclaimer

- **Anime / manga:**  
  *Naruto* and *Naruto Shippuden* by Masashi Kishimoto, Studio Pierrot, and related rights holders.

- **This project:**  
  Built as a **fan‑made, non‑commercial** web zine for educational and portfolio purposes.  
  If you are a rights holder and wish content to be removed or modified, please get in touch.
