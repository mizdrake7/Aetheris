# Aetheris — Vedic & Western Astrology Observatory

A 100% client-side, zero-backend, free GitHub Pages web observatory for **Vedic (Jyotish)** and **Western (Tropical)** astrology with live starfield animations, custom celestial artwork, glowing planetary orbs, and a real astronomical ephemeris engine.

## Features
- **Live Ephemeris Engine (Pure JS):** Meeus solar/lunar series + JPL Standish Keplerian planetary elements, retrograde & combustion detection, and Lahiri / KP / Raman ayanamsas.
- **Interactive Charts, Vargas & Graha Bala:** North Indian (Diamond), South Indian (Square), and Western Circular Wheel SVGs with **D1, D2, D7, D9 (Navamsha), D10 (Career), and D12** charts plus Shadbala-style Planetary Strength & Digbala bars.
- **Daily Cosmic Guide, Gemstones & Numerology:** Live daily life-area scores (Career, Love, Finance, Health, Intuition), Parashari Gemstone (Ratna) & Vedic Mantra recommendations, Lucky Profile, and Pythagorean/Mulank Numerology.
- **Vimshottari Dasha:** Full 120-year Mahadasha → Antardasha → Pratyantardasha timeline highlighting your currently running period.
- **Live Transits (Gochar), Sade Sati & Varshaphal:** Real-time or custom-date transits from Natal Moon & Lagna, Sade Sati monitor, and Tajika Varshaphal (Muntha).
- **Yogas, Doshas & Sarvashtakavarga:** Automatic detection of Gajakesari, Budhaditya, Chandra-Mangal, Pancha Mahapurusha, Vipareeta Raja, Manglik, Kaal Sarp, Kemadruma, plus 337-Bindu SAV chart.
- **Panchang, Choghadiya Muhurta & Chaldean Hora:** Animated Moon phase SVGs, Birth & Live Panchang, Day/Night Choghadiya Muhurta table, and 24 Planetary Hours.
- **Western & Kundli Milan:** Tropical table, Element/Modality charts, Major Aspects, and 36-point Ashtakoota Guna Milan compatibility.
- **Profiles, Shareable Links & Print/PDF:** Save multiple profiles in browser `localStorage`, copy a direct bookmarkable URL hash, or print/save a clean PDF report.

## Deploy to GitHub Pages (Free)

```bash
git init
git add .
git commit -m "Initial commit: Aetheris Astrology Observatory"
git branch -M main
git remote add origin https://github.com/mizdrake7/Aetheris.git
git push -u origin main
```

Then open **GitHub Repo → Settings → Pages**, set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, and click **Save**. Your live site will be available at `https://mizdrake7.github.io/Aetheris/`.
