# Projekt: Layout strojov

- Komunikácia, texty v UI aj commity po slovensky.
- PWA (React 19 + Vite + TypeScript) pre zdieľaný tablet vo výrobe. Dáta sú len v tablete (IndexedDB cez Dexie), žiadny backend.
- Príkazy: `npm install`, `npm run dev`, `npx vitest run`, `npm run build` (robí aj `tsc --noEmit`).
- Push do `main` spustí GitHub Actions: testy, build a nasadenie na GitHub Pages. Väčšie zmeny rob cez vetvu a PR.
- Kde projekt beží: **cloud (claude.ai/code)** – nepotrebuje nič z lokálnej siete. Lokálna kópia na PC je `C:\Users\mhudi\code\layout-strojov`.
