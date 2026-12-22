# The 27 Card Trick

Applicazione web (PWA) in italiano per eseguire e imparare il trucco delle 27 carte, basato sulla rappresentazione dei numeri in base 3.

- **Esibizione** — il computer interpreta uno spettatore silenzioso: nessun suggerimento, nessuna correzione.
- **Allenamento** — cinque lezioni progressive e una palestra con esercizi e aiuti progressivi.

Statica (HTML, CSS, JavaScript senza dipendenze), funziona offline dopo il primo caricamento, installabile su computer, Android e iOS.

## Struttura

```
index.html            pagina principale
manifest.json         manifest PWA
sw.js                 service worker (cache e funzionamento offline)
.nojekyll             evita l'elaborazione Jekyll su GitHub Pages
css/style.css         stile
js/app.js             avvio, navigazione, home, menu allenamento, informazioni
js/trick.js           logica matematica (base 3, distribuzione, ricomposizione, verifica)
js/cards.js           mazzo francese, selezione delle 27 carte, disegno SVG delle carte
js/performance.js     esibizione e lezione 5 (esecuzione completa con aiuti)
js/lessons.js         lezioni 1–4
js/exercises.js       esercizi condivisi da lezioni e palestra
js/gym.js             palestra
js/settings.js        preferenze locali (joker sì/no)
js/ui.js              componenti di interfaccia
icons/                icone e schermate di avvio iOS
tests/verify.mjs      verifica automatica della logica
```

## Pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (per esempio `the-27-card-trick`).
2. Carica **il contenuto** di questa cartella nella radice del repository (puoi trascinare i file nella pagina del repository con *Add file → Upload files*, oppure usare git):
   ```bash
   git init
   git add .
   git commit -m "The 27 Card Trick"
   git branch -M main
   git remote add origin https://github.com/TUO-UTENTE/the-27-card-trick.git
   git push -u origin main
   ```
3. Nel repository apri **Settings → Pages**.
4. In *Build and deployment* scegli **Source: Deploy from a branch**, ramo **main**, cartella **/ (root)**, poi **Save**.
5. Dopo uno o due minuti l'app sarà disponibile su `https://TUO-UTENTE.github.io/the-27-card-trick/`.

Tutti i percorsi sono relativi: l'app funziona sia nella radice di un dominio sia in una sottocartella.

**Aggiornamenti:** quando modifichi i file, cambia anche il valore di `VERSION` in `sw.js` (per esempio `t27-v1.0.1`), così i dispositivi scaricano la nuova versione.

## Installare l'applicazione

**Android (Chrome):** apri l'indirizzo, poi menu ⋮ → *Installa app* (o *Aggiungi a schermata Home*).

**iPhone e iPad (Safari):** apri l'indirizzo in Safari, tocca il pulsante *Condividi* → *Aggiungi alla schermata Home* → *Aggiungi*.

**Computer (Chrome o Edge):** apri l'indirizzo e fai clic sull'icona di installazione nella barra dell'indirizzo, oppure menu → *Installa The 27 Card Trick*. Il pulsante *Installa* compare anche nella schermata Informazioni (ⓘ) quando il browser lo consente.

Dopo il primo caricamento l'app funziona anche senza connessione.

## Provarla sul computer prima di pubblicarla

Il service worker richiede un server (non funziona aprendo `index.html` con doppio clic). Dalla cartella del progetto:

```bash
python3 -m http.server 8000
```

poi apri `http://localhost:8000`.

## Verifica della logica

```bash
node tests/verify.mjs
```

Controlla tutti i numeri da 1 a 27 × tutte le 27 posizioni iniziali della carta × tutti gli ordini delle pile non indicate (5.832 combinazioni), 2.000 trucchi simulati su mazzi mescolati, e 20.000 selezioni del mazzo (27 carte distinte, mai entrambi i joker). La stessa verifica è disponibile nell'app, in Informazioni → *Esegui la verifica*.

## Convenzioni del trucco usate dall'app

- Il mazzo è tenuto **coperto**; le posizioni si contano **dall'alto** (posizione 1 = carta in cima).
- **Distribuzione:** si gira scoperta la carta in cima e la si posa, a rotazione, a sinistra, al centro, a destra.
- **Raccolta:** ogni mazzetto viene capovolto (coperto) e i mazzetti si appoggiano uno sull'altro; **il primo mazzetto appoggiato diventa la parte inferiore del mazzo**.
- Numero scelto N: si calcola N − 1 = a + 3b + 9c; la cifra **a** decide la 1ª ricomposizione, **b** la 2ª, **c** la 3ª (0 = in alto, 1 = al centro, 2 = in basso).

In esibizione il computer tiene una copia virtuale del mazzo: dopo ogni raccolta il mago indica dove ha messo la pila (alto, centro o basso), senza ricevere alcun riscontro. Se la posizione è sbagliata, il trucco semplicemente non riesce.
