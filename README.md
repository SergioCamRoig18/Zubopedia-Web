<div align="center">
  <a href="https://zubopedia.pages.dev/?lang=en">
    <img src="https://zubopedia.pages.dev/og-zubopedia-en.png" alt="Zubopedia: Interactive 3D Guide, Maps & Minigames for Zubo (Nintendo DS)" width="760" />
  </a>

  <h1>Zubopedia</h1>
  <p>
    <strong>An interactive 3D encyclopedia, world maps hub, and daily minigames website for <em>Zubo</em> (Nintendo DS, 2008).</strong>
  </p>

  <p>
    <a href="https://zubopedia.pages.dev/?lang=en">
      <img src="https://img.shields.io/badge/Live_Site-zubopedia.pages.dev-159ee8?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Live Site" />
    </a>
    <a href="https://zubopedia.pages.dev/juegos/zubodle?lang=en">
      <img src="https://img.shields.io/badge/Play-Zubodle_Daily-f57c00?style=for-the-badge" alt="Play Zubodle" />
    </a>
    <img src="https://img.shields.io/badge/Version-1.3.0-e6007e?style=for-the-badge" alt="Version 1.3.0" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Three.js_%2B_model--viewer-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js + model-viewer" />
    <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
    <img src="https://img.shields.io/badge/Cloudflare_Pages_%2B_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Pages + R2" />
    <img src="https://img.shields.io/badge/Languages-ES_%7C_EN_%7C_FR_%7C_DE-8bc600?style=flat-square" alt="Languages: ES, EN, FR, DE" />
  </p>

  <p>
    <a href="https://zubopedia.pages.dev/?lang=en">English</a> ·
    <a href="https://zubopedia.pages.dev/">Español</a> ·
    <a href="https://zubopedia.pages.dev/?lang=fr">Français</a> ·
    <a href="https://zubopedia.pages.dev/?lang=de">Deutsch</a>
  </p>
</div>

---

## About Zubopedia

**Zubopedia** is a free, ad-free, non-profit fan project dedicated to preserving and celebrating ***Zubo***, the 2008 rhythm-RPG developed by EA Bright Light for the **Nintendo DS**.

Because reliable documentation and interactive resources for *Zubo* are scarce across the web, Zubopedia brings together all 55 playable Zubos, the 4 main bosses, all 220 3D combat animations, the 5 overworld maps of Zubalon, verified in-game combat mechanics, and themed browser minigames in a responsive web interface faithful to the game's original Nintendo DS visual style.

> **Note about this repository:** This public repository serves as the official showcase, changelog, and community issue tracker for Zubopedia. The application source code and extracted 3D assets are maintained in a separate private repository.

---

## Key Features

### 1. 3D Zubo & Bosses Catalog (`/catalogo` & `/catalogo/villanos`)
- **All 55 playable Zubos** grouped across their 11 squads, featuring interactive **animated 3D models** (intro jump + idle loop + static pose toggle) and one-click **transparent PNG export**.
- **37 Ult / Special 3D forms** with custom pixel-art toggle icons faithful to each character's 3D prop or transformation.
- **All 220 3D skill animations** (all 4 moves for every Zubo), complete with an interactive playback timeline (play/pause, replay, scrub) and a toggle between **DS Game Camera** (reproducing the original camera angles) and **Free Camera**.
- **3D Bosses section (`/catalogo/villanos`):** Interactive 3D models extracted from the game for **Sleepy Head**, **Icy Head**, **Tech Head**, and **Big Head**, linked bidirectionally with their world map locations.
- **Detailed character tabs (*Profile*, *Trivia*, *Strategy*):**
  - **Interactive 118-skill inspector** showing verified in-game PP cost, base power stage, target scope, real effects, and official localized descriptions, plus a **Combat Statuses & Effects guide**.
  - **Class strategy guides** (*Fighter*, *Defender*, *Performer*) and the exact **31-stage damage scale** (`3` to `135` HP).
  - **42 Zubos with verified trivia** (67 entries per language) covering unique mechanics, unused parameters, internal development names, and active secret pause-menu codes.
- Direct shareable URLs for every individual Zubo and Boss (e.g. `/catalogo/Pinky?lang=en`, `/catalogo/villanos/Engreido?lang=en`).

### 2. Interactive World Maps (`/mapas`)
- Top-screen 2D maps for **all 5 worlds of Zubalon** built with **Leaflet** using custom coordinate space.
- Color-coded clickable regions, landmarks, bosses, and exact unlock locations for all **50 story-mode Zubos**.
- Category filters (*All*, *Zubos*, *Landmarks*, *Bosses*), fullscreen mode, and quick jump links straight from both Zubo and Boss map markers into the 3D Catalog.

### 3. Games Hub & Zubodle (`/juegos`)
- **Zubodle (`/juegos/zubodle`):** A daily *Wordle / Pokedle*-style character guessing game with 8 attempts, streak tracking, hint system (world, squad, class, starting level, shared skills), and spoiler-free emoji result sharing.
- Progress and streaks are stored locally in the browser (`localStorage`): no accounts, no cookies, no tracking banners.

### 4. Multilingual & Responsive
- Fully localized in **4 languages** (**English**, **Spanish**, **French**, and **German**), using official localized names for Zubos, bosses, classes, squads, landmarks, and skills.
- Responsive Nintendo DS-inspired layout tailored for both desktop and mobile viewports.

---

## Screenshots

| Home | 3D Catalog |
| :---: | :---: |
| ![Zubopedia Home](screenshots/home.png) | ![Zubopedia 3D Catalog](screenshots/catalog.png) |

| Interactive Maps | Zubodle Daily Minigame |
| :---: | :---: |
| ![Zubopedia World Maps](screenshots/maps.png) | ![Zubodle Minigame](screenshots/zubodle.png) |

---

## Tech Stack & Engineering Highlights

- **Frontend:** React, Vite, TypeScript / JavaScript, authentic Nintendo DS *Zubo* UI styling with an animated circuit canvas background.
- **3D Rendering & Animation Streaming:** `@google/model-viewer` + Three.js (`GLTFLoader`, custom camera tracks for DS Game Camera mode, PNG snapshot export), with on-demand animated `.glb` delivery hosted on **Cloudflare R2**.
- **Interactive Mapping:** Leaflet with custom image overlays, polygon zones, and custom sprite `DivIcons`.
- **Internationalization:** `i18next` with URL query sync (`?lang=es|en|fr|de`) and persistent browser preference.
- **Edge Hosting & SEO:** Cloudflare Pages + custom **Pages Functions Edge Middleware** (`HTMLRewriter`) dynamically injecting localized `<title>`, meta descriptions, `canonical`, `hreflang`, Open Graph / Twitter cards, and semantic `<noscript>` content across **70 routes × 4 languages**.
- **Privacy:** Zero personal data collected, zero cookies, cookie-free Cloudflare Web Analytics.

---

## Changelog

### `v1.3.0` (2026-12-15)
- Added the **3D Bosses** section to the Catalog (**Sleepy Head**, **Icy Head**, **Tech Head**, and **Big Head**) with bidirectional navigation from World Maps.
- Added the **interactive 118-skill inspector** and **Combat Statuses & Effects guide** verified directly from the game's mechanics, plus refined class strategy guides.
- Expanded verified **Trivia** to **42 Zubos** (67 entries per language) across ES / EN / FR / DE.

### `v1.2.0` (2026-12-13)
- Added animated 3D idle loops and intro jumps for **all 55 Zubos**, **all 220 3D skill animations** (streamed via Cloudflare R2), and **37 Ult / special 3D forms** with custom pixel-art button icons.
- Added **Class Guides**, **31-stage damage table**, and initial Zubo strategy tabs.

### `v1.1.0` (2026-12-11)
- Introduced Catalog tabs (*Profile*, *Trivia*, *Strategy*), 3D skill playback timeline, **DS Game Camera / Free Camera** toggle, and transparent **PNG export**.

### `v0.4.0` (2026-11-21)
- Complete Nintendo DS *Zubo* visual redesign and interactive 3D world carousel.

### `v0.3.0` (2026-11-20)
- Launched the **Games Hub** and the daily **Zubodle** minigame.

### `v0.2.0` (2026-10-12)
- Added interactive Leaflet world maps for all 5 worlds of Zubalon.

---

## Roadmap

- [x] Interactive 3D Catalog for all 55 playable Zubos (with idle animations & PNG export)
- [x] Interactive Leaflet maps for all 5 worlds of Zubalon
- [x] Daily **Zubodle** minigame with streaks & result sharing
- [x] Full 4-language localization (**ES / EN / FR / DE**) & multilingual Edge SEO
- [x] 37 Ult / special 3D forms with custom pixel-art icons
- [x] All 220 3D skill animations with timeline & DS Game Camera mode
- [x] 3D Bosses catalog section (Sleepy Head, Icy Head, Tech Head, Big Head)
- [x] Verified 118-skill inspector, status effects guide, class guides & trivia
- [ ] Individual Strategy guides for more Zubos
- [ ] Zombos & overworld enemies / NPCs showcase
- [ ] **Zuboguesser** minigame (locate in-game screenshots on the world maps)
- [ ] **Zubo Rhythm** minigame (browser-adapted rhythm combat)

---

## Feedback, Bugs & Suggestions

Found a bug, a missing translation, or a lore/strategy detail to improve? You can:
- Open an issue right here in [**GitHub Issues**](https://github.com/SergioCamRoig18/Zubopedia-Web/issues).
- Or reach out by email via the contact address in the footer of [zubopedia.pages.dev](https://zubopedia.pages.dev/?lang=en).

---

## Legal Notice

Zubopedia is a non-profit fan website created out of appreciation for *Zubo* (Nintendo DS). *Zubo* and all related characters, models, names, and artwork are trademarks and property of **Electronic Arts Inc.** This project is not affiliated with, endorsed by, or sponsored by Electronic Arts. No ROMs or copyrighted game files are hosted for download.
