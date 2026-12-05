# js-fetch

Esercizio da fare da soli sugli argomenti di sabato 5/12: le **chiamate AJAX** con `fetch` e i due `.then`, il JSON, la query string, gli errori con `.catch`. Ogni traccia fa una chiamata AJAX a un'API pubblica diversa e mette i dati in pagina. Servono anche le cose delle settimane scorse: il DOM e i form, gli oggetti e gli array di oggetti, il destructuring, `forEach`, il `localStorage` (solo nel bonus).

Si fanno solo richieste **GET**, come a lezione.

## Cosa devi fare

Ci sono cinque tracce, dalla più facile alla più difficile, più un bonus:
- 01 · il tuo indirizzo IP;
- 02 · una risposta sì o no, con la sua gif;
- 03 · il cliente misterioso, una persona inventata con foto, email e città;
- 04 · i post di un utente, scelto con un numero;
- 05 · il convertitore da euro a Bitcoin;
- bonus · il convertitore che si ricorda l'ultimo cambio.

Ogni traccia ha la sua pagina HTML, già scritta e già collegata al CSS e al suo file JavaScript. **Scrivi solo nel file `.js`** della traccia: HTML e CSS non si toccano. Fai le tracce in ordine: non devi finirle tutte in una sera.

## Prima di cominciare

- **Suggerimenti AI di Antigravity spenti**, come a lezione: l'autocompletamento ti scriverebbe la riga intera.
- **Apri le pagine con Live Server** (tasto destro sul file `.html`, **Open with Live Server**), non con il doppio clic, come a lezione: così la pagina ha un indirizzo `http://` come quelle vere. Se si apre un browser diverso da Chrome, copia l'indirizzo `http://127.0.0.1:5500/...` in Chrome.
- **Strumenti per sviluppatori sempre aperti**: F12 (su Mac Cmd+Opt+J). Ti servono due schede:
  - **Console**, per gli errori e i tuoi `console.log`;
  - **Network** (Rete), con il filtro **Fetch/XHR**: ogni chiamata è una riga. Cliccala: in **Headers** vedi indirizzo, metodo e status, in **Response** quello che ha risposto il server.
- Per il bonus ti serve anche la scheda **Application**, alla voce **Local storage**.
- Serve la connessione a internet: i dati arrivano da server veri, e cambiano. Il tuo IP, la risposta sì o no, il cliente e il prezzo del Bitcoin non saranno quelli scritti qui come esempio.

## Cosa trovi qui

```
├── 01-indirizzo-ip.html … 05-convertitore-bitcoin.html   ← una pagina per traccia
├── bonus-ultimo-cambio.html
├── css/style.css                                         ← già pronto
├── js/
│   ├── 01-indirizzo-ip.js                                ← qui scrivi il codice della traccia 1
│   ├── …
│   └── bonus-ultimo-cambio.js
├── README.md                                             ← questo file
├── AGENTS.md                                             ← le istruzioni per il tutor AI
└── TUTOR.md                                              ← le note del docente sull'esercizio, per il tutor AI
```

## Come lavori su ogni traccia

Ogni file `.js` contiene già l'**endpoint** della traccia, in una costante, e lo scheletro dei commenti. Dentro il file:

1. **Apri l'endpoint nella barra degli indirizzi** del browser e leggi il JSON. È un oggetto o un array? Dove sta il dato che ti serve? Prima di scrivere codice devi sapere rispondere.
2. **Scrivi gli STEPS**: i passi in italiano, uno per riga, prima del codice.
3. **Scrivi il codice**, con nomi parlanti in italiano (`testoIp`, `campoDomanda`, `elencoPost`, `prezzoBitcoin`), non `x`, `res` o `data`.
4. **Apri la pagina** con Live Server e fai **tutte** le prove di "Come verifichi". Alcune prove ti chiedono di cambiare per un momento una riga: poi rimetti tutto com'era.
5. **Fai un commit** quando la traccia funziona. Una traccia, un commit.

Il **Suggerimento** è chiuso: aprilo solo se resti bloccato.

## Come consegnare

1. Fai il **fork** di questa repo con il bottone **Fork** in alto a destra e lascia il nome `js-fetch`. Il fork è la tua consegna: così il docente la vede.
2. Clona il **tuo** fork sul computer (`git clone` con l'indirizzo del tuo fork, non di questa repo) e apri la cartella in Antigravity.
3. Dopo ogni traccia: `git add`, poi `git commit` con un messaggio che dice quale traccia hai fatto, poi `git push` sul tuo fork.
4. Non c'è una scadenza. Quando hai finito, incolla il link del tuo fork nel canale del corso.

---

## Le tracce

### 01 · Il tuo indirizzo IP

*Ogni computer collegato a internet si presenta ai server con un indirizzo. Chiediamo a un'API qual è il tuo.*

Pagina `01-indirizzo-ip.html`, codice in `js/01-indirizzo-ip.js`. Endpoint: `https://api.ipify.org?format=json`.

- **Obiettivo**: appena si apre la pagina, una chiamata AJAX all'endpoint. Stampa in console i dati arrivati e scrivi nel paragrafo `#testo-ip` la frase `Il tuo indirizzo IP pubblico è ` seguita dal tuo indirizzo. Mentre aspetti la risposta, il paragrafo dice `Cerco il tuo indirizzo...`. Se la risposta non arriva, dice `Non riesco a trovare il tuo indirizzo: sei connesso?`.
- **Come verifichi**:
  - in console c'è un oggetto con una chiave sola, come `{ip: '151.38.120.45'}`, e nella pagina la frase con lo stesso indirizzo;
  - in Network, filtro Fetch/XHR, c'è una riga con metodo GET e status 200. In Response leggi lo stesso indirizzo della pagina;
  - per prova, scrivi male il dominio dell'endpoint (`api.ipifi.org`) e salva: la pagina dice `Non riesco a trovare il tuo indirizzo: sei connesso?` e in Network la riga è rossa, senza status. La risposta non è arrivata, quindi scatta il `.catch`. Poi rimetti l'endpoint com'era;
  - per prova, togli `?format=json` dall'endpoint e ricarica: la pagina dice di nuovo `Non riesco a trovare...`. Apri l'endpoint senza `?format=json` nel browser: il server risponde con un testo che non è JSON, e `risposta.json()` non riesce a trasformarlo. Poi rimetti l'endpoint com'era.

<details>
<summary>Suggerimento</summary>

È la catena di sabato: `fetch`, il primo `.then` che apre la busta con `risposta.json()`, il secondo `.then` che riceve i dati, e il `.catch` per quando la risposta non arriva. Il messaggio di attesa si scrive **prima** della chiamata, quello con l'indirizzo **dentro** il secondo `.then`. Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch#fetch), capitoli 9 e 11.

</details>

### 02 · Sì o no?

*Non sai decidere? Fai una domanda: un'API risponde sì o no, con una gif.*

Pagina `02-si-o-no.html`, codice in `js/02-si-o-no.js`. Endpoint: `https://yesno.wtf/api`.

- **Obiettivo**: quando si invia il form, la pagina **non si ricarica** e:
  - se la domanda è vuota (anche solo spazi), il paragrafo `#testo-risposta` dice `Scrivi una domanda.` in rosso, con la classe `errore`, e **non parte nessuna chiamata**;
  - altrimenti il paragrafo dice `Ci penso...`, poi la domanda seguita dalla risposta in italiano: `Pizza stasera? Sì!` oppure `Pizza stasera? No!`. Se la risposta è `maybe`, scrivi `Forse!`;
  - sotto compare l'immagine `#gif-risposta` con la gif della risposta.
- **Come verifichi**:
  - in console, a ogni domanda, un oggetto come `{answer: 'no', forced: false, image: 'https://yesno.wtf/assets/no/16-….gif'}`;
  - nella pagina la frase e la gif dicono la stessa cosa. Fai più domande: la risposta cambia a caso, e anche la gif;
  - invia il form vuoto, poi con tre spazi: compare l'avviso rosso e in Network **non** c'è nessuna riga nuova. Poi fai una domanda vera: l'avviso torna del colore normale;
  - nel tuo codice `yes` e `no` sono tradotti da te: nella pagina non c'è mai scritto `yes` o `no`.

<details>
<summary>Suggerimento</summary>

È il form del 28/11: `submit`, `preventDefault`, `.value` e `trim`. La chiamata parte dentro l'ascoltatore, dopo il controllo del campo vuoto. Il dato in `image` è un **indirizzo di immagine**: va nel `src`, come il cane del giorno in laboratorio. Per tradurre la risposta basta una piccola funzione con `if`. Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch#pagina), capitolo 12.

</details>

### 03 · Il cliente misterioso

*Il bar vuole provare la sua pagina clienti con persone inventate. Un'API ne crea una nuova a ogni chiamata.*

Pagina `03-cliente-misterioso.html`, codice in `js/03-cliente-misterioso.js`. Endpoint: `https://randomuser.me/api/`.

- **Obiettivo**: tre passi.
  1. Scrivi la funzione `creaCardCliente(cliente)`: prende **un** cliente, lo scompone con il **destructuring** e **restituisce** il testo HTML della sua card, fatto così (le classi sono già nel CSS):
     ```html
     <article class="card-cliente">
       <img src="indirizzo della foto grande" alt="Holly Rose">
       <div>
         <h2>Holly Rose</h2>
         <p>holly.rose@example.com</p>
         <p>Tulsa, United States</p>
       </div>
     </article>
     ```
  2. Scrivi la funzione `mostraCliente()`: fa la chiamata AJAX e mette la card del cliente arrivato nel `section` `#card-cliente`. Mentre aspetta, il pulsante `#pulsante-cliente` è disattivato.
  3. Chiama `mostraCliente()` all'apertura e a ogni click su `Un altro cliente`.
- **Come verifichi**:
  - in console un oggetto come `{results: Array(1), info: {…}}`: il cliente **non** è lì, è dentro l'array `results`;
  - nella pagina c'è **una** card, con foto, nome e cognome, email, città e nazione. Nella pagina non c'è mai scritto `undefined` né `[object Object]`;
  - a ogni click la card cambia e non se ne aggiunge un'altra: in Elements dentro `#card-cliente` c'è sempre un solo `article`;
  - in Network → Throttling → **Slow 4G**, clicca: il pulsante resta grigio finché non arriva il cliente. Poi rimetti **No throttling**;
  - per prova, nel secondo `.then` stampa `dati.name`: leggi `undefined`. Poi togli la riga.

<details>
<summary>Suggerimento</summary>

Prima apri l'endpoint e segui il percorso fino al dato: `results` è un array con un elemento solo, e dentro `name`, `location` e `picture` sono a loro volta oggetti. La foto è in `picture.large`. È la stessa coppia di funzioni del team di sabato, `creaCardMembro` e `mostraTeam`, con un cliente solo. Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch#json), capitoli 8 e 12.

</details>

### 04 · I post di un utente

*Una piccola bacheca: scegli un utente e leggi i titoli di tutto quello che ha scritto.*

Pagina `04-post-utente.html`, codice in `js/04-post-utente.js`. Endpoint: `https://jsonplaceholder.typicode.com/posts`. Si può filtrare per utente con la query string, per esempio `https://jsonplaceholder.typicode.com/posts?userId=3`.

- **Obiettivo**: quando si invia il form, la pagina **non si ricarica** e:
  - se il numero manca o non è maggiore di zero, il paragrafo `#conteggio-post` dice `Scrivi il numero di un utente.` con la classe `errore`;
  - altrimenti fa la chiamata AJAX per **quell'utente**, costruendo l'indirizzo con la query string;
  - scrive `L'utente 3 ha scritto 10 post.` in `#conteggio-post` e mette nella lista `#lista-post` un `li` per ogni post, con il suo titolo (`title`). Il numero lo conta JavaScript;
  - se l'utente non ha post, scrive `L'utente 11 non ha scritto post.` e la lista resta vuota;
  - a ogni invio la lista si svuota prima: non si aggiungono post a quelli di prima.
- **Come verifichi**:
  - con `3`: in console `(10) [{…}, {…}, …]`, nella pagina `L'utente 3 ha scritto 10 post.` e dieci titoli, il primo è `asperiores ea ipsam voluptatibus modi minima quia sint`;
  - in Network l'indirizzo della chiamata finisce con `?userId=3`. Prova con `7`: l'indirizzo cambia, e anche i titoli;
  - con `11`: in console `(0) []`, nella pagina `L'utente 11 non ha scritto post.`. L'array vuoto non è un errore: in Network lo status è 200;
  - con il campo vuoto e con `0`: l'avviso, e nessuna riga nuova in Network.

<details>
<summary>Suggerimento</summary>

Apri l'endpoint con `?userId=3` nel browser: arriva un **array** di oggetti, e di ogni oggetto ti serve solo `title`. L'indirizzo si costruisce con un template literal, come i dadi del laboratorio. Per la lista: una variabile che parte vuota, un `+=` per ogni post dentro il `forEach`, e una sola scrittura in pagina alla fine. Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch#query-string), capitoli 7 e 12.

</details>

### 05 · Il convertitore di Bitcoin

*Quanti Bitcoin compri con 100 euro? Il prezzo cambia ogni minuto: lo chiediamo a un'API.*

Pagina `05-convertitore-bitcoin.html`, codice in `js/05-convertitore-bitcoin.js`. Endpoint: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=eur`.

- **Obiettivo**: quando si invia il form, la pagina **non si ricarica** e:
  - se l'importo non è maggiore di zero, il paragrafo `#testo-cambio` dice `Scrivi un importo maggiore di zero.` con la classe `errore`;
  - altrimenti dice `Chiedo il prezzo del Bitcoin...`, poi fa la chiamata AJAX e scrive il risultato così: `100.00 € = 0.002426 BTC (1 BTC = 41221 €)`. Gli euro con due decimali, i Bitcoin con sei. Il calcolo lo fa JavaScript: euro diviso prezzo di un Bitcoin;
  - se il prezzo non arriva, il paragrafo dice `Il prezzo non è arrivato: riprova fra un minuto.` con la classe `errore`.
- **Come verifichi**:
  - in console un oggetto come `{bitcoin: {…}}`: il prezzo è dentro, un livello più giù;
  - con `100`: la frase come sopra, con il prezzo di adesso. Controlla il conto con la calcolatrice: 100 diviso il prezzo scritto;
  - con `0`, con un numero negativo e con il campo vuoto: l'avviso, e nessuna riga nuova in Network;
  - dopo un avviso, un importo giusto: la frase torna del colore normale;
  - in Network scegli **Offline** (nel menu dove c'è scritto "No throttling") e converti, senza ricaricare: compare il messaggio del `.catch`. Poi rimetti **No throttling**.

  CoinGecko gratis accetta **poche richieste al minuto**. Se clicchi tanto, in Network compare lo status **429** (troppe richieste): il JSON che arriva non ha `bitcoin` e scatta il tuo messaggio di errore. Aspetta un minuto e riprova.

<details>
<summary>Suggerimento</summary>

Apri l'endpoint nel browser e segui il percorso fino al numero: `bitcoin`, poi `eur`. È il cambio euro-dollari del laboratorio: il form con `preventDefault` e `Number`, il controllo dell'importo, poi la chiamata. Il prezzo è un numero: ti serve solo una divisione e `toFixed`. Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch#errori-rete), capitoli 11 e 12.

</details>

---

## Bonus (facoltativo)

Solo se hai finito le tracce. Stesse regole: STEPS, prove, un commit.

### Bonus · L'ultimo cambio

*Il convertitore si ricorda l'ultima conversione, anche dopo F5.*

Pagina `bonus-ultimo-cambio.html`, codice in `js/bonus-ultimo-cambio.js`. Stesso endpoint della traccia 05.

- **Obiettivo**: parti dal tuo codice della traccia 05. In più:
  - dopo ogni conversione riuscita, salva nel localStorage, con la chiave `'ultimoCambio'`, **un oggetto** con l'importo in euro, l'importo in Bitcoin e il prezzo usato;
  - il paragrafo `#ultimo-cambio`, in alto, dice `Ultimo cambio: 250.00 € = 0.006065 BTC` con i valori salvati, oppure `Nessun cambio salvato.` se non c'è niente;
  - il paragrafo è giusto anche **appena si apre la pagina**, prima di convertire.
- **Come verifichi**:
  - la prima volta: `Nessun cambio salvato.`. Se vedi un cambio vecchio, cancella la chiave in Application → Local storage e ricarica;
  - converti 250 euro: la frase del cambio e, in alto, `Ultimo cambio: 250.00 € = …`, con gli stessi Bitcoin;
  - in Application → Local storage la chiave `ultimoCambio` contiene un testo come `{"importoEuro":250,"importoBitcoin":0.006064869847893064,"prezzoBitcoin":41221}`. Se ci leggi `[object Object]`, hai salvato l'oggetto senza trasformarlo in testo;
  - F5: la frase del cambio sparisce, quella in alto resta uguale;
  - un importo sbagliato non cambia l'ultimo cambio salvato.

<details>
<summary>Suggerimento</summary>

È il team che resta del 3/12: `JSON.stringify` prima di `setItem`, `JSON.parse` dopo `getItem`, e un `if` per quando `getItem` dà `null`. Il paragrafo si scrive in due momenti, all'apertura e dopo ogni conversione: una piccola funzione evita di scrivere due volte la stessa cosa. Il salvataggio va **dentro** il secondo `.then`, dove i numeri ci sono. Dispensa [Il localStorage](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-storage#json-stringify), capitoli 6 e 7.

</details>

---

## Per ripassare

- Dispensa [HTTP, chiamate AJAX e API](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-fetch): HTTP, status code, AJAX e API, endpoint, query string, JSON, `fetch` e i due `.then`, `.catch`, i dati in pagina.
- Dispensa [Il localStorage](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-storage) per il bonus, e [Oggetti parte 2](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object-2) per il destructuring.
- MDN: [Fetch API](https://developer.mozilla.org/it/docs/Web/API/Fetch_API), [Response.json()](https://developer.mozilla.org/en-US/docs/Web/API/Response/json), [Status code HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).
- Quando qualcosa non va: prima guarda in Network se la chiamata è partita e che cosa ha risposto il server, poi stampa in console i dati nel secondo `.then`. Il primo valore strano ti dice dove guardare.
- Ricorda come si dice: si fa **una chiamata AJAX a un'API**.

Se usi l'AI, il file `AGENTS.md` la fa lavorare da tutor: ti fa domande e ti indica dove guardare, senza darti la soluzione.
