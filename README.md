# Simulatore Costo Risorse Umane – Eway

App installabile (PWA). Pubblicata con GitHub Pages: il sito mostra index.html.

- `index.html`: l'app (libreria Excel, mappa e logo incorporati).
- `contratti.json`: dati dei CCNL. All'apertura l'app lo legge e aggiorna i contratti senza reinstallare nulla.
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: servono per «Installa app» e per l'uso offline.

## Aggiornare i contratti
1. Modificare i dati nell'app (simulatore_hr.html, oggetto CCNL_DATA) e lanciare `python3 crea_pubblicazione.py`.
2. `git add -A && git commit -m "Aggiornamento contratti" && git push` dalla cartella pubblicata.
3. Chi ha l'app aperta vede i nuovi contratti al prossimo avvio (con internet).
