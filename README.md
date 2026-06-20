# 🎰 Sorsoló

Látványos, **audiovizuális sorsoló webalkalmazás**, amely egy résztvevő-listából
véletlenszerűen kihúzza a győztest – izgalmas, show-jellegű élménnyé varázsolva
az egészet. Egyetlen, önálló HTML fájl, külső függőség és build-lépés nélkül.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-none-success)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## 🌐 Élő demó

👉 **[gabcsibevibecoder.github.io/Sorsolo](https://gabcsibevibecoder.github.io/Sorsolo/)**

## ✨ Funkciók

- **Slot-machine stílusú névpörgő** – a nevek gyorsulva, majd lassulva váltakoznak,
  és a kártya megáll a nyertesen.
- **Hangok kód-generálva** (Web Audio API, nincs hangfájl):
  - pörgés közben emelkedő hangmagasságú „tick" hangok,
  - nyertesnél felfelé futó fanfár + záróakkord.
- **Konfetti-eső és arany ragyogás** a nyertes felfedésekor.
- **Animált csillagos háttér** (canvas részecskerendszer).
- **Súlyozott esély (opcionális):** alapból mindenkinek egyenlő az esélye,
  de jegyek hozzáadásával (–/+ gombok) arányosan növelhető egy-egy résztvevő esélye.
- **Nyertes felugró ablak** a jegyek számával és a nyerési százalékkal.
- **Példa-lista betöltése** egy kattintással, valamint teljes lista törlése.
- **Reszponzív** – asztali és mobil nézet is.
- **Magyar nyelvű** felület.

## 🚀 Használat

Nincs szükség telepítésre vagy szerverre.

1. Töltsd le vagy klónozd a repót.
2. Nyisd meg az [`index.html`](index.html) fájlt egy böngészőben
   (Chrome / Edge / Firefox) – elég dupla kattintással is.
3. Add meg a résztvevőket (Enter vagy a **Hozzáad** gomb).
4. Igény szerint állítsd a jegyek számát a **–/+** gombokkal (alapból mindenki 1 jegy).
5. Nyomd meg a **🎲 Sorsolás!** gombot, és élvezd a show-t!

> Legalább **2 résztvevő** szükséges a sorsoláshoz.
> A hang a böngészők szabályai miatt az első kattintás után indul.

## 🧮 Hogyan működik a sorsolás?

A program minden résztvevőhöz a jegyei számának megfelelő számú „sorsjegyet"
tesz egy közös kalapba, majd ebből húz egyenletes eloszlással:

```
Anna (1 jegy), Béla (1 jegy), Csilla (3 jegy)
→ kalap: [Anna, Béla, Csilla, Csilla, Csilla]
→ Csilla esélye 3/5 = 60%
```

Alapértelmezetten mindenki 1 jeggyel indul, így **egyenlő az esély**.

## 🛠️ Technológia

- Tiszta **HTML + CSS + JavaScript**, minden egyetlen fájlban.
- **Web Audio API** a procedurális hangokhoz.
- **Canvas API** + `requestAnimationFrame` a háttéranimációhoz.
- **CSS keyframe** animációk a slot-, glow-, konfetti- és reveal-effektekhez.
- Nincs külső könyvtár, nincs build, nincs internetkapcsolat-igény.

## 📄 Licenc

[MIT](LICENSE)
