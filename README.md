<div align="center">

<a href="https://soul-of-hero.vercel.app"><img src="media/hero.svg" alt="RAGNAROK: THE LAST ISLAND — Fourteen days. One island. The end of the world." width="100%"></a>

# RAGNAROK: THE LAST ISLAND

**Humanity has one island left. What will you do with the time that remains?**

A top-down pixel-art survival action RPG with a real-time world clock,<br>
free-form exploration, crafting, base building and an approaching apocalypse.

[![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React 19](https://img.shields.io/badge/React-19-265C70?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![Vite 7](https://img.shields.io/badge/Vite-7-705DA8?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Canvas 2D](https://img.shields.io/badge/Renderer-Canvas%202D-9B7550?style=flat-square)](#inside-the-engine)
[![WebGL 2](https://img.shields.io/badge/WebGL-2-A44732?style=flat-square&logo=webgl&logoColor=white)](#inside-the-engine)
[![Status](https://img.shields.io/badge/Status-In%20development-6B765C?style=flat-square)](#project-status)

<a href="https://soul-of-hero.vercel.app"><img src="https://img.shields.io/badge/PLAY%20IN%20YOUR%20BROWSER-E4B768?style=for-the-badge&logoColor=16131B" alt="Play in your browser"></a>

**[The experience](#the-experience)** · [World gallery](#the-world-of-veyra) · [Engine](#inside-the-engine) · [Play](#play) · [Controls](#controls)

<sub>SINGLE PLAYER &nbsp; / &nbsp; LOCAL-FIRST SAVES &nbsp; / &nbsp; ENGLISH + TIẾNG VIỆT</sub>

</div>

---

## The experience

You arrive on **Veyra**, humanity's last refuge, as the forces of the Elders prepare for the island's destruction. You are not a chosen hero following a mandatory questline. You are an adventurer with limited supplies, a world to discover, and a finite amount of time.

<p align="center">
  <a href="media/elder-encounter.webp"><img src="media/elder-encounter.webp" width="850" alt="Animated in-game QA capture of an encounter with an Elder"></a>
  <br><sub><strong>AN ELDER ENCOUNTER</strong> &nbsp; / &nbsp; Actual in-game QA capture · animated WebP</sub>
</p>

| The systems | The choices they create |
| :--- | :--- |
| **Survival** | Manage vitality, hunger, thirst, temperature, equipment and the supplies you can actually carry. |
| **Exploration** | Venture across Veyra, discover resources and points of interest, and investigate secured locations. |
| **Crafting & industry** | Gather, salvage, research recipes, use stations, refine materials and decide how to spend scarce resources. |
| **Shelter & logistics** | Construct and maintain a base, organize storage, move supplies with carts or vehicles, and choose when to head back out. |
| **Action combat & Cores** | Dodge, attack, use weapons and experiment with elemental Core abilities. |
| **The end of the world** | Prepare for Ragnarok, decide what to risk, and pursue the game's end-of-run objectives on your own terms. |

The systems are intended to connect rather than act as isolated menus: a resource gathered in the world can become equipment, a building or an industrial input.

## The world of Veyra

<table>
  <tr>
    <td width="50%" valign="top"><a href="media/wilderness.webp"><img src="media/wilderness.webp" width="440" alt="Survivor carrying a stone axe in a woodland at golden hour"></a><br><strong>01 / The living wilderness</strong><br><sub>Gather resources, read the terrain and find a route worth taking.</sub></td>
    <td width="50%" valign="top"><a href="media/dusk.webp"><img src="media/dusk.webp" width="440" alt="A survivor beside a marsh at dusk"></a><br><strong>02 / The island after dark</strong><br><sub>Weather, daylight and the terrain change the look of the world.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="media/building.webp"><img src="media/building.webp" width="440" alt="Building interface and a roofed shelter with crafting stations"></a><br><strong>03 / Build a foothold</strong><br><sub>Turn materials into shelter, storage and equipment.</sub></td>
    <td width="50%" valign="top"><a href="media/world-map.webp"><img src="media/world-map.webp" width="440" alt="Veyra field chart with named regions, structures and waypoints"></a><br><strong>04 / Chart the unknown</strong><br><sub>Read the map, plan expeditions and mark places of interest.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="media/typhon.webp"><img src="media/typhon.webp" width="440" alt="Typhon in a snowy arena with a large purple attack telegraph"></a><br><strong>05 / Face the Elders</strong><br><sub>Read the threat, manage your position and survive elemental attacks.</sub></td>
    <td width="50%" valign="top"><a href="media/ragnarok.webp"><img src="media/ragnarok.webp" width="440" alt="Ragnarok HUD with an endgame countdown and glowing ground fissures"></a><br><strong>06 / The final 72 hours</strong><br><sub>The landscape and stakes change as the end of the run approaches.</sub></td>
  </tr>
</table>

<p align="center"><a href="media/title-screen.webp">Title screen</a> · <a href="media/weather-motion.webp">Weather in motion</a> · <a href="media/core-motion.webp">Core VFX in motion</a> · <a href="media/ragnarok-motion.webp">Ragnarok in motion</a></p>

<sub>Gallery images and animations are authentic in-game captures from visual-overhaul QA builds. Some scenes use controlled positions, times and equipment to demonstrate individual systems; they are not claims of full-run completion or final release quality. The cover and clock graphic are editorial illustrations.</sub>

## Fourteen days until Ragnarok

<p align="center"><img src="media/timeline.svg" width="100%" alt="The run lasts up to 336 real hours. Ragnarok begins at hour 264 and occupies the final 72 hours."></p>

A run lasts up to **336 real hours (14 days)**, with **Ragnarok during the final 72 hours**. The world clock is not limited to time spent actively playing: the offline-return system processes the elapsed time when a saved run is resumed. Explore, prepare or return to your shelter on your own schedule, with the consequences of that clock in mind.

The following is an example of the freedom the game is designed around, not a compulsory quest sequence:

```mermaid
flowchart LR
    A[Landfall] --> B[Explore and gather]
    B <--> C[Craft and research]
    C <--> D[Build and maintain shelter]
    B <--> E[Combat and expeditions]
    D <--> E
    E --> F[Prepare for Ragnarok]
    D --> F
    F --> G[End of run]
```

## Inside the engine

<div align="center">

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-265C70?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-23889B?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-705DA8?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-64784C?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)
[![Playwright](https://img.shields.io/badge/Playwright-497454?style=flat-square)](https://playwright.dev/)

[![Canvas 2D](https://img.shields.io/badge/Canvas%202D-9B7550?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![WebGL2 / GLSL](https://img.shields.io/badge/WebGL2%20%2F%20GLSL-A44732?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL2RenderingContext)
[![Web Audio](https://img.shields.io/badge/Web%20Audio-AD824B?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![IndexedDB](https://img.shields.io/badge/IndexedDB-536B77?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
[![Web Workers](https://img.shields.io/badge/Web%20Workers-58617E?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)

</div>

**A custom browser-game runtime, not a React-rendered game world.** TypeScript owns gameplay rules, simulation and state. Canvas 2D draws the world; a single WebGL2 presenter composites GPU effects when available; React provides the interface above the game image.

```mermaid
flowchart LR
    I[Player input] --> S[TypeScript simulation]
    S --> C[Canvas 2D world]
    C --> G[WebGL2 compositor]
    G --> F[Presented frame]
    S --> H[React HUD and screens]
    H --> F
    S --> P[Snapshot persistence]
    W[Offline-return worker] --> P
    P --> S
```

| Layer | Technology / implementation |
| :--- | :--- |
| **Game logic** | TypeScript 5.9 · custom simulation, world state and gameplay rules. |
| **World & geography** | Regional world windows, multiple floors, terrain queries and authored geographical data. |
| **Pixel renderer** | Canvas 2D · classic 640 × 360 stage with integer scaling. |
| **GPU effects** | WebGL2 / GLSL ES 3.0 · unified VFX compositor, a single GPU presenter and fallback presentation. |
| **Atmosphere & art** | Procedural pixel art, lighting, material response, weather, bloom and world effects. |
| **Interface** | React 19 · Tailwind CSS 4 · Pixelify Sans and VT323. |
| **Sound** | Web Audio API · separate mix buses, spatial cues, procedural sound fallback and licensed sound assets. |
| **Persistence** | IndexedDB / local storage · versioned snapshots and checksum validation. |
| **Background processing** | Web Workers · offline-return simulation and save processing. |
| **Build & deployment** | Vite 7 · npm · static web build hosted on Vercel. |
| **Verification** | Vitest 4, TypeScript checks, Playwright 1.55 and deterministic visual QA. |

The architecture above is a high-level portfolio overview. The game implementation and production assets are not distributed through this showcase.

## Play

<p align="center">
  <a href="https://soul-of-hero.vercel.app"><img src="media/title-screen.webp" width="750" alt="Ragnarok title screen with a golden pixel wordmark and the eclipsed sun over Veyra"></a>
  <br><sub>In-game title screen · development capture</sub>
</p>

<div align="center">

<a href="https://soul-of-hero.vercel.app"><img src="https://img.shields.io/badge/ENTER%20VEYRA-E4B768?style=for-the-badge" alt="Enter Veyra"></a>

</div>

Open the game in your browser. No installation is required for the web build. Saves are local to the browser and site; keep a backup before changing builds or clearing site data.

## Controls

| Input | Action | Input | Action |
| :--- | :--- | :--- | :--- |
| WASD / arrow keys | Move | I | Inventory |
| Mouse | Aim | C | Craft |
| Left mouse button | Attack / use held item | B | Build |
| Space | Dodge-roll | R | Research (at a table) |
| E | Interact | M | Map |
| F | Pull / release cart | Tab | Skills and knowledge |
| 1–8 / mouse wheel | Quickbar | J | Journey ledger |
| Esc | Menu, save, settings | | |

## Project status

**Playable web build · active development.** Survival, exploration, crafting, base building, combat and persistence are implemented systems. Long-run balance, broader world and settlement outcomes, integration and human playtesting remain in development.

This repository is a public portfolio and media showcase, not a source-code distribution or an open-source release. It contains only presentation material.

### Credits

An independent game project by [Khanh-glitch](https://github.com/Khanh-glitch).

Pixel-art interface fonts include Pixelify Sans and VT323 (SIL Open Font License). Audio includes procedural sound and licensed sound assets from Sonniss GameAudioGDC. Third-party technologies and assets retain their respective rights.

---

<div align="center">

**RAGNAROK: THE LAST ISLAND**<br>
<sub>Fourteen days. One island. The end of the world.</sub><br><br>
**[Return to Veyra ↗](https://soul-of-hero.vercel.app)**

</div>
