<div align="center">

# Leon Vasari — Curved VHS Archive

**Single-file interactive cinema archive featuring a 36-tape 3D curved VHS shelf, dot-screen halftone kanji, spring-physics navigation, `clip-path` monograph dossiers with 7-circle SVG ink-blot reveals, a full 12-film catalogue, restoration journal, and a live 24fps canvas Screening Room player.**

<p>
  <a href="https://github.com/AHMEDALIGHORI"><img src="https://img.shields.io/github/followers/AHMEDALIGHORI?label=Follow%20%40AHMEDALIGHORI&style=for-the-badge&logo=github&logoColor=white&labelColor=141414&color=1F3FB0" alt="Follow AHMEDALIGHORI" /></a>
  <img src="https://img.shields.io/badge/3D%20Shelf-36%20Curved%20VHS%20Tapes-1F3FB0?style=for-the-badge" alt="3D Shelf" />
  <img src="https://img.shields.io/badge/Stack-HTML%20%C2%B7%20CSS%20%C2%B7%20Vanilla%20JS-141414?style=for-the-badge" alt="Vanilla Stack" />
  <img src="https://img.shields.io/badge/License-MIT-4ade80?style=for-the-badge" alt="MIT License" />
</p>

<img src="assets/vasari-showcase.gif" alt="Leon Vasari Curved VHS Archive animated showcase" width="100%" />

</div>

---

## Archive Features & Motion Craft

| Feature | Implementation |
| :--- | :--- |
| **3D Curved VHS Shelf (`36` Virtual Tapes)** | Single `rAF` loop driving `3×12` infinite looped tapes along an integrated arc (`scl(u) = 1/(1+(|u|/U)^1.6)`), receding smaller, lower, and darker into a shallow bowl. Active tape turns `90°` in 3D (`translateZ` + `rotateY`) to reveal its illustrated front cover with pointer tilt & floor shadow. |
| **Halftone Kanji & Paper Grain** | Vertical `映画` / `の記憶` rendered via `3×3px` radial dot-screen `background-clip: text` behind the shelf; fixed multiply SVG `feTurbulence` paper grain overlay. |
| **Zero-Fade Mask-Slide Captions** | WAAPI `translateY(±105%)` clipped swaps (`650ms cubic-bezier(.2,.8,.2,1)`) for English title, `ROMAJI / KANJI`, cobalt rule, and `YEAR — GENRE`. |
| **`1955–1990` Timeline Ruler** | Interpolated cobalt dot glides along 36 yearly ticks (with wrap handling); clicking any point glides shortest-path to the nearest film. |
| **Ink-Blot Detail Dossier** | Clicking a cover expands a full-screen `#F3F0EA` paper sheet via `clip-path: inset(...)` (`1050ms`) while **7 staggered SVG circles** bleed the poster in through `feTurbulence` + `feDisplacementMap` (`scale: 120`). |
| **35mm Screening Room Player** | Live `<canvas>` projection player (`WATCH THE FILM / 映画を見る` or Play Ring) with subtle 16mm grain, 4 chapter jumps, scrubbable timeline, live subtitle switcher (`EN` / `日本語` / `OFF`), aspect ratio switch (`1.37:1` / `1.85:1` / `2.35:1`), and optional Web Audio ambient tone. |
| **Complete Archive Website** | **`FILMS`** (all 12 tall `474:900` VHS covers, genre/decade filters, search & `localStorage` Watchlist), **`ABOUT`** (biography, chronological table & Box Set inquiry `#LV-XXXX`), **`JOURNAL`** (4 film essays linked to dossiers), and **`MENU`** (cobalt bilingual quick-jump index). |

---

## Complete Filmography (1958–1989)

| # | Title | Kanji | Year | Genre | Runtime |
| :-: | :--- | :--- | :-: | :--- | :-: |
| 01 | The Silent Valley | 静かな谷 | 1958 | Drama | 104 min |
| 02 | The Blue Hour | 青の刻 | 1962 | Romance | 97 min |
| 03 | River of Salt | 塩の川 | 1964 | Drama | 121 min |
| 04 | The Last Summer | 最後の夏 | 1966 | Drama | 109 min |
| 05 | The Green Road | 緑の道 | 1969 | Mystery | 101 min |
| 06 | **Noon in Ashes** | 灰の正午 | 1971 | Western | 112 min |
| 07 | The Observer | 観察者 | 1973 | Thriller | 96 min |
| 08 | The Fallen Birds | 落ちた鳥 | 1975 | Drama | 118 min |
| 09 | Light in the Storm | 嵐の灯 | 1978 | Drama | 127 min |
| 10 | The Long Tide | 長い潮 | 1981 | Drama | 99 min |
| 11 | A Quiet War | 静かな戦争 | 1985 | Comedy | 103 min |
| 12 | Red Door | 赤い扉 | 1989 | Thriller | 114 min |

---

## Quick Start

```bash
git clone https://github.com/AHMEDALIGHORI/leon-vasari.git
cd leon-vasari
python -m http.server 8799
# Open http://localhost:8799
```

---

## License

Released under the [MIT License](LICENSE) © 2026 [Ahmed Ali Ghori](https://github.com/AHMEDALIGHORI).
