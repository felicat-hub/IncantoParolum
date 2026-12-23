# Incanto Parolum

*La scuola di magia delle parole.* Un'app per recuperare la grammatica italiana con **10 minuti al giorno**: ortografia, verbi e analisi logica, con un compagno che evolve dall'uovo al drago.

## Come si usa

Apri l'indirizzo dell'app nel browser e **installala**: così ha l'icona come un'app, si apre a schermo intero e funziona anche senza internet.

- **PC (Chrome o Edge):** clicca l'icona di installazione nella barra degli indirizzi (un monitor con la freccia), oppure menu ⋮ → *Installa Incanto Parolum*.
- **Android (Chrome):** menu ⋮ → *Aggiungi a schermata Home* / *Installa app*.
- **iPhone/iPad (Safari):** tasto Condividi → *Aggiungi alla schermata Home*.

Su iPhone è importante installarla: Safari può cancellare i dati dei siti non installati dopo alcune settimane senza uso.

## Più giocatori

Dall'Area genitori → **Profili** si aggiunge un giocatore con nome e classe (scuola media, quarta elementare o terza elementare completata: per le elementari il catalogo esclude modi, congiuntivo/condizionale, imperativo/participi/gerundi e i termini che si studiano più avanti). Ogni profilo può avere un **disegno segreto** di 3 figure, da toccare in ordine per entrare: evita di giocare per sbaglio sul profilo dell'altro.

Con la sincronizzazione attiva ogni profilo ha il suo file nel repository dei dati (`progressi.json` per il primo, `progressi-<id>.json` per gli altri); collegando un nuovo dispositivo, i profili presenti in rete vengono trovati da soli.

## Dove stanno i dati

Di base i progressi restano **solo sul dispositivo**: nessun account, nessun server.

**Sincronizzazione (facoltativa).** Nell'*Area genitori → ☁️ Sincronizzazione* si può collegare un repository GitHub **privato** dove l'app salva il file `progressi.json`: all'apertura scarica la versione più recente, a fine lezione la salva. Così PC e telefono restano allineati e GitHub conserva ogni versione.
Serve una chiave *fine-grained* con accesso **solo** a quel repository e permesso **Contents: Read and write**. La chiave resta salvata sul dispositivo e non entra mai nel codice né nel file dei progressi.

Su un dispositivo nuovo: nella schermata iniziale tocca *Ho già dei progressi su un altro dispositivo*, poi collega la sincronizzazione.

Senza sincronizzazione, per spostare i progressi: *Area genitori → Scarica backup* su un dispositivo, poi *Carica backup da file* sull'altro.

## Promemoria serale

Nell'*Area genitori → 🔔 Promemoria serale* il telefono si iscrive alle notifiche (serve la sincronizzazione attiva). L'iscrizione viene salvata nel repository dei dati, cartella `promemoria/`.
Ogni sera alle 19, ora italiana, l'azione *Promemoria serale* del repository dei dati legge i progressi: se la lezione del giorno non è ancora fatta, manda la notifica; se è già fatta, anche su un altro dispositivo, non manda niente.

- Funziona su Android con Chrome e sul PC con Chrome o Edge. Su iPhone, da iOS 16.4, solo con l'app aggiunta alla schermata Home.
- La chiave privata per firmare le notifiche è il secret `VAPID_PRIVATE_KEY` del repository dei dati. La chiave pubblica è in `src/app.js` e nello script dell'azione.
- Per una prova: nel repository dei dati apri *Actions → Promemoria serale → Run workflow*.
- GitHub può far partire le azioni programmate con qualche minuto di ritardo.

## Per chi sviluppa

- `src/content.js` — abilità, regole ed esercizi (la prima opzione è sempre quella giusta)
- `src/avatar.js` — compagni, evoluzioni, scenari, oggetti e poteri
- `src/app.js` — motore: sessioni, ripetizione dilazionata, combo, area genitori
- `src/index.src.html` — pagina e stili

Aggiornare l'app pubblicata:

```bash
cd src
node validate.js          # controlla la banca esercizi
python3 build.py --pwa    # crea dist/
cp -r dist/. ..           # copia nella radice del repository
```

Prima di pubblicare un aggiornamento, cambia `VERSION` in `src/pwa/sw.js`: così i dispositivi scaricano la versione nuova.

### Regola per gli esercizi

Ogni esercizio aggiunto o modificato va controllato a mano prima di pubblicare:

1. **Risposta giusta**: corretta secondo la norma insegnata a scuola; se la grafia o l'uso sono oscillanti (es. «se stesso/sé stesso», «pensare qualcuno»), l'esercizio non si usa.
2. **Distrattori**: nessuna opzione sbagliata deve essere in realtà accettabile; per le risposte da scrivere, elencare tutte le forme corrette.
3. **Frase**: naturale, senza costruzioni ambigue o colloquiali (es. «Ai bambini gli piacciono»).
4. **Spiegazione**: vera, coerente con le formule delle lezioni e con gli altri esercizi.
5. **Livello e classe**: livello (base/medio/sfida) sensato; verificare che il filtro per le elementari escluda ciò che non è adatto.

Poi `node validate.js` (controlli automatici: struttura, doppioni, opzioni duplicate, spiegazioni mancanti) e i test.

