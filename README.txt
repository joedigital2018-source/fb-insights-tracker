# FB Insights Tracker (PWA)

Questa è una mini-app (PWA) che ti fa:
- Caricare screenshot degli Insights Facebook
- Estrarre numeri con OCR (Tesseract.js)
- Salvare per data sul telefono (localStorage)
- Confrontare con il giorno precedente
- Esportare in CSV

## Come usarla (semplice)
1) Metti questa cartella su un hosting statico (anche gratis) oppure su un PC con un mini-server.
2) Apri `index.html` da Chrome (meglio HTTPS/localhost).
3) Menu ⋮ → "Aggiungi alla schermata Home" per installarla.

## Opzione A: GitHub Pages (gratis)
1) Crea un repo su GitHub (es. `fb-insights-tracker`)
2) Carica dentro questi file (index.html, manifest.json, service-worker.js, icone)
3) Repo → Settings → Pages → Deploy from branch → `main` / root
4) Apri l'URL e installa dal telefono.

## Opzione B: PC/Chromebook (veloce)
Se hai un PC/Chromebook:
- Installa Node.js
- Apri un terminale nella cartella e lancia:
  npx serve .
Oppure:
  python -m http.server 8080
Poi apri: http://localhost:8080

## Note importanti
- OCR non è perfetto: se sbaglia, correggi nei campi "Dettagli OCR" e premi "Salva correzioni".
- I dati sono salvati sul dispositivo. Se cambi telefono, non ci sono più (ma puoi esportare CSV).
