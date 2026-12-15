[README.md](https://github.com/user-attachments/files/36363531/README.md)
# 🎄 Kerst Quiz (GitHub Pages)

Kahoot-achtige quiz. De spelleider opent de site, spelers scannen de QR-code en doen mee.
De spelleider-browser is de "server": spelers verbinden direct met dat scherm (via PeerJS/WebRTC).

## Online zetten
1. Maak op github.com een nieuwe repository (bijv. `kerstquiz`). Voor gratis GitHub Pages moet die **Public** zijn.
2. Upload deze 3 bestanden in de root: `index.html`, `qr.js`, `peerjs.min.js` (Add file > Upload files).
3. Ga naar Settings > Pages > Source: **Deploy from a branch**, Branch: `main`, map `/ (root)` > Save.
4. Na ~1 minuut staat de quiz op `https://JOUWNAAM.github.io/kerstquiz/`.

## Spelen
- Open de link **op de computer die op de beamer staat**. Dat is het spelleiderscherm met de QR-code.
- Collega's scannen de QR-code (die bevat `...?j=...`) en vullen hun naam in.
- Laat het spelleiderscherm open staan tot het einde. Verversen mag, spelers koppelen vanzelf weer.
- Het spelleiderstabblad moet maar op één apparaat tegelijk open zijn.
