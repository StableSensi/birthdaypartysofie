# Fødselsdagsinvitation — Sommerdans i Fælledparken

Interaktiv invitation (privat event). Én selvstændig HTML-fil — ingen dependencies, intet build-step.

## Sådan lægger du den live med GitHub Pages

1. Opret et nyt repository på github.com (f.eks. `invitation`) — vælg **Public**.
2. Upload indholdet af denne mappe (`index.html` + denne README) via **Add file → Upload files**.
3. Gå til **Settings → Pages** → under *Build and deployment* vælg **Deploy from a branch** → branch `main`, mappe `/ (root)` → **Save**.
4. Efter ca. 1 minut er invitationen live på:
   `https://<dit-brugernavn>.github.io/invitation/`
5. Send linket i gruppechatten.

## Teknisk

- Lyd genereres live med Web Audio (ingen lydfiler) — kræver ét tryk for at starte (browserkrav).
- Rytmespil: 4 slag i takt (±165 ms ved 100 BPM) låser invitationen op.
- Fonte hentes fra Google Fonts; falder pænt tilbage til systemfonte uden net.
- Virker på iOS Safari, Android Chrome og desktop.
