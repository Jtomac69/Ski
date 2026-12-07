# Ski analyzer – analisi della sciata da video (PWA iPhone, offline)

Web app per Safari/iPhone che analizza un **video della Galleria** (non in tempo reale): zoom sullo sciatore,
angoli di tibie, bacino e busto, ritmo delle curve, traccia dei piedi e KPI della discesa.
Stessa base dello Squat coach: **MediaPipe Pose Landmarker** (`@mediapipe/tasks-vision` 1.2.3) + **EfficientDet-Lite0**
per trovare le persone, tutto in locale. **Il video non esce dal telefono** e non viene salvato.

## Uso
1. *Scegli video dalla Galleria* (Modello: Full; 30 fotogrammi/s; per gli slow-motion imposta il fattore ×4/×8).
2. **Tocca lo sciatore** (riquadri tratteggiati = persone trovate). Se è piccolo: **due dita** per ingrandire
   (o i tasti −/+, *Adatta* per tornare a tutto il fotogramma), **un dito** per spostarti; ▭ = disegna un riquadro.
   Toccando da ingrandito, il ritaglio iniziale è proporzionato allo zoom.
   Con la barra scegli il fotogramma da cui partire. → *Analizza*.
3. Analisi fotogramma per fotogramma (barra di avanzamento; *Stop* tiene quanto analizzato).
4. Riproduzione (1×, 0,5×, 0,25×, barra di scorrimento):
   - **Zoom** che segue lo sciatore; **Scheletro** on/off
   - tibie sx (arancio) / dx (azzurro) con angolo dalla verticale, linea del **bacino** (magenta), **busto** (giallo),
     linea tratteggiata piedi → bacino con l'**inclinazione**
   - tracce dei piedi sulla neve (ultimi 2,5 s), in alto le ultime curve: `CURVA 3 SX · 36° · 1,24 s`
   - pannello in basso **Ritmo curve** (inclinazione SX/DX nel tempo, scia come nel mock); tocca per **Traccia piedi**
5. **KPI**: riepilogo, grafici, tabella curve (tocca una riga per andare alla curva), **CSV** (curve + fotogrammi).
6. **Riseleziona**: se il tracking salta su un'altra persona, fermati dove sbaglia, ritocca lo sciatore: rianalizza da lì.

## Come funziona
- **Selezione e tracking**: la pose gira su un ritaglio 320×320 centrato sullo sciatore (così funziona anche quando è
  piccolo nell'inquadratura e ignora le altre persone). Il ritaglio segue il bounding box dei punti + velocità; scarta pose
  anatomicamente impossibili o che saltano; se lo perde, EfficientDet cerca la persona più vicina alla posizione prevista.
- **Moto della camera**: block matching su 48 riquadri dello sfondo (immagine ridotta a 160 px, sciatore escluso),
  mediana robusta → traslazione + zoom tra fotogrammi. Serve per riportare i piedi in coordinate "neve" (traccia).
- **Post-elaborazione**: filtro outlier (Hampel sull'inclinazione), interpolazione buchi ≤ 0,4 s, smoothing gaussiano
  (σ 50 ms sui punti, 80 ms sull'inclinazione per la segmentazione).
- **Curve**: una curva va da un cambio di spigolo al successivo = passaggio per lo zero dell'inclinazione
  (isteresi ±7°). La prima e l'ultima (tagliate dal video) sono "parziali" e fuori dai KPI.

## Metriche
| KPI | definizione |
|---|---|
| Inclinazione | linea centro piedi → centro bacino vs verticale dell'immagine, massimo per curva |
| Durata curva, cadenza | tempo tra due cambi di spigolo; curve/min; regolarità = CV della durata |
| Asimmetria SX/DX | differenza % di inclinazione (e durata) tra curve a sinistra e a destra |
| Angolazione d'anca | inclinazione gambe − inclinazione busto all'apice (+ = busto più verticale) |
| Rapidità cambio spigolo | velocità (°/s) dell'inclinazione al passaggio per lo zero |
| Tibie | angolo dalla verticale di interna/esterna; parallelismo = differenza tra le due |
| Flessione ginocchia | 180° − angolo anca-ginocchio-caviglia (2D), esterna/interna all'apice |
| Bacino / spalle | inclinazione della linea rispetto all'orizzontale, + = lato interno più basso |
| Larghezza base | distanza piedi / lunghezza gamba |
| Qualità | % fotogrammi con sciatore, % con moto camera stimato, % in vista laterale |

## Limiti (onesti)
- Tutti gli angoli sono **2D nel piano dell'immagine**. Buoni da davanti/dietro con telefono dritto; di lato l'inclinazione
  non si vede. Camera dall'alto/basso e prospettiva alterano i valori: confronta curve, lati e discese riprese in modo simile.
- La flessione delle ginocchia vista da davanti è **sottostimata** (la coscia è di scorcio).
- La traccia dei piedi dipende dalla stima del moto della camera: su neve senza texture o con panning molto veloce deriva.
  Prospettiva non corretta: è la forma della traiettoria, non una mappa in metri.
- Riferimenti simili: Carv (sensori nelle solette: misura spigolo e pressione direttamente, più preciso), app di
  video-analisi come Dartfish/Kinovea (angoli 2D manuali), studi di pose estimation su sci alpino che usano proprio
  inclinazione COM-base d'appoggio e angolazione come indicatori (stesse definizioni usate qui).

## Contenuto
```
index.html              app (unico file di codice)
sw.js                   service worker: precache (cambia VERSION a ogni modifica)
manifest.webmanifest    nome, icone, standalone
icons/                  icone
lib/                    tasks-vision 1.2.3 (ESM + wasm)
models/                 pose_landmarker lite/full/heavy, efficientdet_lite0 (persone)
avvia.bat               test locale con tunnel Cloudflare (porta 8001)
.nojekyll
```
Precache: app + wasm + Lite + Full + EfficientDet (~37 MB). Heavy si salva al primo uso online.

## Pubblicare su GitHub Pages (da Windows, come lo squat)
Repo **separato** (es. `ski`), pubblico; heavy (30 MB) supera il limite di upload web, quindi git:
```powershell
cd D:\ski
git init -b main
git add .
git commit -m "Ski analyzer PWA"
git remote add origin https://github.com/Jtomac69/ski.git
git push -u origin main
```
Settings → Pages → *Deploy from a branch* → `main` / `/ (root)`. URL: `https://jtomac69.github.io/ski/`.
Su iPhone: Safari → Condividi → **Aggiungi alla schermata Home**, apri una volta online dall'icona e aspetta
"Offline pronto ✓". Aggiornamenti: modifica, **incrementa `VERSION` in `sw.js`**, commit e push.
