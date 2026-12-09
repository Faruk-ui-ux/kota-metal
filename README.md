# KOTA Metal (demo sajt)

Statički sajt, bez build koraka. Primjer firme je izmišljen, imena kupaca, brojevi i poslovi su demo sadržaj.

## Objava na GitHub Pages
1. Napravi repozitorij i ubaci sve iz ovog foldera (index.html, img, vid, vendor) u korijen.
2. Settings, Pages, Source: Deploy from a branch, main, / (root).
3. Za mapu je potreban github.io domen (živa mapa se učitava samo tamo), na drugim domenima se vidi slika mape.

## Struktura
- `index.html` sve u jednom fajlu (CSS i JS), GSAP, ScrollTrigger i Lenis su u `vendor/`
- `vid/hero.mp4` i `vid/hero-m.mp4` hero video (desktop i telefon), `img/hero-poster.jpg` je prvi kadar
- `img/` fotografije, sve su WebP/JPG
