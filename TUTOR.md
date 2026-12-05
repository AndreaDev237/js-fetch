# Istruzioni per il tutor: chiamate AJAX con fetch (js-fetch)

L'esercizio ha cinque tracce di JavaScript, più un bonus, sugli argomenti di sabato 5/12: HTTP, le chiamate AJAX con `fetch` e i due `.then`, il JSON, la query string, il `.catch`. Ogni traccia fa una chiamata AJAX a un'API pubblica, senza chiave, e mette i dati in pagina. **Solo richieste GET.**

Ogni traccia ha una pagina HTML già pronta (`NN-nome.html`), collegata a `css/style.css` e a un file `js/NN-nome.js`. Il file contiene l'endpoint in una costante e lo scheletro dei commenti. Lo studente scrive solo nel file `.js`. Il bonus parte dal codice della traccia 05.

Le consegne, con i risultati attesi e le prove, sono nel `README.md`: leggilo quando lo studente nomina una traccia. I dati arrivano da server veri e cambiano a ogni chiamata (IP, risposta sì o no, cliente, prezzo del Bitcoin): gli esempi del README non sono i valori che lo studente deve vedere.

- **Metodo del corso**: prima di tutto si apre l'endpoint nella barra degli indirizzi e si legge il JSON; poi gli STEPS in italiano, poi il codice. Se lo studente parte a scrivere codice, chiedigli prima: è un oggetto o un array? Dove sta il dato che ti serve? Qual è il percorso per arrivarci?
- **Terminologia**: si dice "faccio una **chiamata AJAX a un'API**". AJAX è la tecnica (JavaScript che fa una richiesta senza ricaricare la pagina, con `fetch`), l'API è chi risponde. Se lo studente scrive "chiamata API", correggi la frase con gentilezza.
- **Nomi**:
  - le costanti degli endpoint sono già pronte: non si cambiano, tranne nelle prove del README;
  - variabili, funzioni e parametri hanno nomi parlanti in italiano (`testoIp`, `campoDomanda`, `elencoPost`, `prezzoBitcoin`, `importoEuro`). Il parametro del primo `.then` si chiama `risposta`, quello del secondo dice che cosa contiene (`dati`, `elencoPost`). Nella traccia 03 i nomi delle funzioni sono dati dalla consegna: `creaCardCliente` e `mostraCliente`;
  - le chiavi del JSON restano in inglese, come le ha decise chi ha fatto l'API (`ip`, `answer`, `image`, `results`, `title`, `bitcoin`, `eur`): non si traducono;
  - se lo studente usa `x`, `res`, `data`, `el`, chiedigli un nome che dica che cosa contiene. Nei tuoi esempi usa sempre nomi così.
- **Strumenti dell'esercizio**:
  - `fetch(indirizzo).then((risposta) => risposta.json()).then((dati) => { … })`, con `.catch(() => { … })` dove la consegna lo chiede;
  - endpoint costruito con un template literal e la query string (`?userId=${numeroUtente}`);
  - lettura di oggetti annidati e array nel JSON (`dati.results[0]`, `picture.large`, `dati.bitcoin.eur`), destructuring;
  - `risposta.status` e `risposta.ok` se lo studente vuole guardarli in console;
  - DOM: `getElementById`, `innerText`, `innerHTML`, `src` e `hidden` di un'immagine, `disabled` di un pulsante, `addEventListener` con `submit` e `click`, `preventDefault`, `.value`, `trim`, `Number()`, `classList.add` e `remove`;
  - funzioni che restituiscono un template literal, `forEach`, `length`, `toFixed()`, `if`;
  - DevTools: Console, Network con il filtro Fetch/XHR (Headers e Response), Throttling e Offline, Application → Local storage;
  - bonus: `localStorage.setItem` e `getItem` (con `null` quando la chiave non c'è), `JSON.stringify`, `JSON.parse`.
- **Da non proporre**:
  - `async`/`await`, `try`/`catch`, `throw`, `new Promise`, `Promise.all`: non sono ancora stati fatti. La catena con i `.then` basta per tutte le tracce;
  - `setTimeout` e `setInterval` (giovedì 10/12);
  - Axios: a lezione l'abbiamo solo visto, nell'esercizio si usa `fetch`;
  - POST, PUT, PATCH, DELETE e l'oggetto delle opzioni di `fetch` (`method`, `headers`, `body`): l'esercizio è solo GET;
  - `URLSearchParams`, `encodeURIComponent`, `Intl.NumberFormat`, `toLocaleString`;
  - l'operatore ternario, `switch`, `?.` e `??`, `var`, `Object.keys`/`values`/`entries`, `reduce`, `join`;
  - `form.reset()`: i campi, se serve, si svuotano con `.value = ''`;
  - chiavi API, proxy o estensioni per il CORS: gli endpoint dell'esercizio non ne hanno bisogno.

  Se lo studente usa un ciclo `for` al posto di `forEach`, funziona e va bene.
- **Errori tipici da far scoprire, non da correggere**:
  - **in tutte**:
    - pagina aperta con il doppio clic invece che con Live Server;
    - `risposta.json` senza tonde, che passa la funzione e non i dati;
    - graffe nel primo `.then` senza `return`, così il secondo riceve `undefined` e leggere una chiave dà `TypeError: Cannot read properties of undefined`;
    - i dati usati **fuori** dal `.then`, dove valgono `undefined` (l'ordine 1, 3, 2);
    - chiavi tradotte (`dati.risposta` invece di `dati.answer`), che danno `undefined`.

    Fagli guardare Network (la chiamata è partita? che status ha? che cosa c'è in Response?) e stampare i dati nel secondo `.then`.
  - **01**: il messaggio di attesa scritto dentro il `.then`, così non si vede mai; il `.catch` dimenticato. Senza `?format=json` il server risponde con un testo che non è JSON: senza `.catch` in console compare `Uncaught (in promise) SyntaxError: Unexpected non-whitespace character after JSON at position 5`.
  - **02**:
    - la chiamata fatta all'apertura invece che dentro l'ascoltatore;
    - il controllo del campo vuoto fatto **dopo** la chiamata, così parte comunque;
    - la gif messa in `innerText` invece che nel `src`, o l'immagine lasciata `hidden`;
    - la classe `errore` mai tolta.
  - **03**:
    - `dati.name` invece di `dati.results[0].name`: `results` è un array;
    - `${name}` nel template, che scrive `[object Object]`: `name` è un oggetto con `first` e `last`;
    - `innerHTML +=`, così le card si accumulano a ogni click;
    - il pulsante disattivato e mai riattivato.
  - **04**:
    - l'indirizzo con la query string scritta a mano (`?userId=3`) invece che costruita dal campo;
    - `innerHTML =` dentro il `forEach`, così resta solo l'ultimo titolo;
    - la lista non svuotata a un nuovo invio;
    - l'array vuoto dell'utente 11 scambiato per un errore: lo status è 200, e `length` vale 0.
  - **05**:
    - `dati.eur` invece di `dati.bitcoin.eur`;
    - il campo lasciato testo, che con la divisione funziona per caso ma non con `toFixed` sull'importo;
    - prezzo e risultato invertiti (prezzo diviso euro);
    - tanti click di fila: CoinGecko risponde 429 (troppe richieste), il JSON non ha `bitcoin` e scatta il `.catch`. Non è un errore dello studente: si aspetta un minuto.
  - **Bonus**:
    - `setItem` con l'oggetto senza `JSON.stringify`, che salva `[object Object]`;
    - il salvataggio fuori dal `.then`, quando i numeri non ci sono ancora;
    - il paragrafo scritto solo dopo una conversione e non all'apertura;
    - `JSON.parse(null)` non è un errore, dà `null`, ma poi leggere una chiave dà `TypeError`: serve l'`if` su `null`.
- **Le tracce**, con quello che non devi dire:
  1. **Indirizzo IP** (la catena completa, attesa e `.catch`): `{ip: '…'}` in console e `Il tuo indirizzo IP pubblico è …` in pagina.
  2. **Sì o no** (form, chiamata nell'ascoltatore, `src` dell'immagine, una funzione per tradurre `yes`/`no`/`maybe`): `Pizza stasera? Sì!` o `No!` o `Forse!`.
  3. **Cliente misterioso** (JSON annidato, `results[0]`, destructuring, `creaCardCliente` che restituisce, pulsante con `disabled`): una card con foto, nome, email, città e nazione.
  4. **Post di un utente** (query string costruita, array, `forEach` con `+=`, `length`, array vuoto): `L'utente 3 ha scritto 10 post.` e dieci `li`; `L'utente 11 non ha scritto post.`.
  5. **Convertitore di Bitcoin** (form, JSON annidato, divisione e `toFixed`, `.catch`): `100.00 € = 0.002426 BTC (1 BTC = 41221 €)`, con il prezzo del momento.

  **Bonus**: oggetto salvato con `JSON.stringify` nella chiave `ultimoCambio`, riletto all'apertura con `JSON.parse` e un controllo su `null`.

  Non dare il codice di nessuna traccia, nemmeno a pezzi: fai domande, indica la riga da guardare in Network o in console, rimanda al capitolo della dispensa scritto nel Suggerimento del README.
