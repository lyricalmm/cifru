# 🔐 CIFRU - Retro Hacker Code-Breaking Puzzle Game

**CIFRU** este un joc retro, inspirat de tematica terminalelor de hacking și a calculatoarelor vechi cu tub catodic (CRT), bazat pe conceptul clasic de Mastermind/Cercetare de coduri secrete. Jocul are 30 de niveluri de dificultate crescătoare și este scris integral în limba română.

Live Demo: [https://lyricalmm.github.io/cifru/](https://lyricalmm.github.io/cifru/)

---

## 🚀 Caracteristici principale

- 📟 **Grafică retro realistă:** Simulator de ecran CRT bombat, efect de flicker, scanlines și font de terminal (`VT323`).
- 🌊 **Ploaie de particule Matrix:** Fundal interactiv cu o ploaie digitală de particule verzi care sporește atmosfera retro-hacker-ului.
- 🔊 **Efecte sonore integrate:** Sunet de boot, taste sonore uniforme generate programatic cu Web Audio API (fără fișiere externe).
- 💾 **Salvare automată progres:** Progresul jocului este salvat automat local prin `localStorage`, permițând continuarea de unde ai rămas.
- 🧩 **30 de niveluri unice:** Niveluri cu coduri de lungimi și dificultăți diverse care îți vor pune la încercare logica.

---

## 🎮 Cum se joacă?

1. **Obiectivul:** Ghicește codul format din cifre unice ales aleatoriu de sistem în numărul de încercări limitat.
2. **Indicii (Dots):** După fiecare verificare a unui cod introdus:
   - Cerculețele **Verzi** indică cifre corecte plasate pe poziția corectă.
   - Cerculețele **Portocalii** indică cifre corecte dar plasate pe o poziție greșită.
3. **Control:** Folosește butoanele de pe keypad-ul ecranului sau tastele numerice de pe tastatură pentru a introduce cifrele.

---

## 🛠️ Detalii Tehnice

Jocul este dezvoltat complet "Single-File" pentru a fi ușor de rulat și partajat:
- **HTML5:** Structura semantică a aplicației.
- **CSS3:** Efecte avansate de glow, scanlines, animații, flexbox/grid responsive și curbură CRT.
- **JavaScript (Vanilla):** Generator de sunet (Web Audio API), motorul de joc, salvarea stării și animațiile de particule pe Canvas.

---

## 📝 Licență

Acest proiect este licențiat sub licența MIT. Dezvoltat în scop didactic și recreativ.
