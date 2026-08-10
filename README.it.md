# fundamenta — Convenzioni

> **Traduzione italiana di [`README.md`](README.md).** Le due versioni si
> modificano **nello stesso commit**: se una cambia senza l'altra è un difetto,
> non una svista da recuperare poi. In caso di divergenza fa fede l'inglese.

Principi ispiratori della scrittura di codice per applicazioni web.

Non è uno standard e non è un regolamento: è la struttura portante di quello che
scrivo — quello che resta uguale quando cambiano il progetto, il dominio e il
committente. Se un giorno ti trovi a leggere il mio codice, questo documento è la
risposta alla domanda «perché avrà fatto così?». Oppure potresti adottarlo.

---

## Filosofia

Ogni scelta serve la chiarezza, la sicurezza e la manutenibilità.
Niente magie, niente programmazione voodoo: il codice fa quello che dice e dice
quello che fa. Una classe una responsabilità, un modello un'entità, un endpoint
una risorsa.

Ogni principio qui sotto l'ho inseguito a naso e spesso imparato sbagliando.

## Principi

- **KISS** (Keep It Simple, Stupid) — Sempre la soluzione più semplice che
  funziona. La complessità è nemica della comprensione, e i progetti ci pensano
  già da soli a diventare complicati.
- **DRY** (Don't Repeat Yourself) — Ogni pezzo di conoscenza ha una sola
  rappresentazione, non ambigua. La duplicazione non è inelegante: **diverge**.
  Le due copie partono identiche, poi una viene corretta e l'altra no, e nessuno
  se ne accorge finché qualcuno non entra dalla porta sbagliata.
- **YAGNI** (You Aren't Gonna Need It) — Risolvi il problema di oggi, oggi. La
  complessità che aggiungi adesso la paga qualcun altro, tutti i giorni, per
  tutta la vita del sistema.
- **SoC** (Separation of Concerns) — Ogni parte fa una cosa sola. Il modello
  interroga, l'API modifica, la vista mostra. Niente God Object.
- **Non stupire** — Il codice si comporta come chi lo legge si aspetta. Nessun
  effetto collaterale nascosto, nessuna funzione che fa una seconda cosa oltre a
  quella che il nome promette. Un nome che mente è un difetto, anche quando il
  programma funziona.
- **Fail Fast** — Quando qualcosa va storto, fermati. Mai trascinare un errore
  nel codice sperando che si sistemi da solo.
- **Fail Safe** — Quando fallisci, fallisci in sicurezza. Mai lasciare il sistema
  in uno stato incoerente.
- **Gli errori non passano mai in silenzio** — Una lettura che fallisce e
  restituisce «nessun risultato» trasforma un errore in un fatto: la coda è
  vuota, la ricerca non ha trovato nulla. È la bugia peggiore, perché non
  insospettisce nessuno: un errore lo si va a guardare, un elenco vuoto lo si
  crede. Il silenzio è accettabile solo quando è una scelta di cui sai dire il
  perché — un `void` dichiarato è una scelta — mai quando è semplicemente il
  comportamento che è rimasto lì.
- **Sapere da che parte cade ogni controllo** — Ogni difesa, quando si rompe,
  blocca tutto o lascia passare tutto. Non esiste l'opzione neutra, esiste solo
  quella deliberata. Un freno che si blocca fa più danni di quelli che evita; un
  controllo d'accesso che si spegne quando il suo servizio è giù non era un
  controllo. Stessa domanda, risposte opposte, tutte e due giuste nel loro
  contesto. Quello che non è mai accettabile è non essersela posta, la domanda, e
  scoprire la risposta il giorno in cui cede.
- **Capacità, non livelli** — Chiedi *«questo utente può fare questa cosa?»*, mai
  *«che livello ha?»*. Una gerarchia lineare di ruoli costringe a mentire non
  appena la realtà presenta qualcuno che può fare A ma non B mentre il suo
  «superiore» può fare B ma non A.
- **Distingui ciò che difendi da ciò che subisci** — Metà di quello che sembra
  una scelta di architettura è un vincolo che non hai scelto tu: una macchina che
  non verrà aggiornata, un formato che decide qualcun altro, una scadenza.
  L'altra metà è una tua posizione. Tieni due elenchi separati: mescolarli fa
  mentire il documento sulle ragioni.
- **Böhm–Jacopini (1966)** — Sequenza, selezione e iterazione bastano: è un
  teorema, non un'opinione. Niente salti fuori dalla struttura, niente furbizie
  che il lettore debba eseguire nella testa per capire dove si va a finire.
  Quando una funzione prende una forma che avrebbe bisogno di un diagramma per
  essere spiegata, dai un nome a una delle sue parti — non aggiungere
  un'etichetta.
  Questo **non** è un argomento contro le guardie. Una fila piatta di
  precondizioni in cima — «chi può stare qui, cosa dev'essere vero» — seguita dal
  lavoro vero è esattamente ciò che si legge come prosa. Il difetto a cui mira la
  regola è l'uscita *annidata*: il `return` sepolto dentro il terzo `if` di un
  ciclo, dove il lettore non capisce più quali strade arrivano in fondo. Guardie
  in cima: sì. Uscite in mezzo: spezza la funzione.

## Stack

Alla data di stesura questi sono gli attrezzi del mestiere che uso. Niente di
quello che segue dipende da questa tabella: cambia il linguaggio, cambia il
database, la struttura resta quella.

| Livello   | Cosa uso              | Note                                      |
|-----------|-----------------------|-------------------------------------------|
| Backend   | PHP 8.x (puro)        | Nessun framework                          |
| Frontend  | JavaScript (puro)     | Nessun framework, nessun bundler          |
| Markup    | HTML (puro)           | Nessun template engine                    |
| Stile     | CSS (puro)            | Nessun preprocessore                      |
| Database  | MariaDB / SQLite      | Prepared statement, nessun ORM            |
| API       | REST su HTTP          | Impara prima l'HTTP e `curl`, poi il resto |

## Architettura

### Struttura delle directory

```
public/                  <- l'unica directory servita dal web server
  index.php              <- front controller (punto d'ingresso unico)
  css/  js/  icons/      <- risorse statiche
  api/                   <- endpoint che modificano lo stato
  pages/                 <- pagine, raggiungibili solo tramite il router
src/                     <- classi dell'applicazione, fuori dal docroot
  Model/                 <- un modello per entità
includes/                <- parti condivise, bootstrap
tests/                   <- test automatici
scripts/                 <- manutenzione da riga di comando
sql/                     <- cartelle di servizio: non le usa l'applicazione,
  migrations/               le usiamo noi. Storia dello schema, in ordine;
  ddl/                      struttura (tabelle, viste, indici);
  dml/                      dati di servizio e correzioni;
  dql/                      interrogazioni di verifica, scritte a mano.
```

Tutto quello che sta fuori da `public/` è fisicamente irraggiungibile via HTTP.
Codice, dipendenze, configurazione e log non sono «protetti» da una regola che
qualcuno può cancellare: stanno dove il web server non può guardare.

### Una porta sola

Tutte le richieste entrano da un unico punto, e la tabella delle rotte sta in un
file solo, leggibile per intero in una schermata. Se per sapere quali URL
esistono devi cercare per il progetto, il progetto ha già cominciato a sfuggirti
di mano.

```
Browser -> web server -> public/index.php (router)
  -> bootstrap (costanti, sessione, autenticazione)
  -> public/pages/*.php (pagina)  oppure  public/api/*.php (endpoint)
```

### Le pagine mostrano, le API cambiano

Separazione netta e senza eccezioni: una pagina rende e non modifica nulla; ogni
modifica passa da una chiamata all'API. Niente POST di form, niente azioni
nascoste dentro una vista.

Il guadagno non è l'eleganza REST, è che **esiste un solo elenco di punti in cui
lo stato può cambiare**. Quell'elenco lo puoi leggere, contare e verificare uno
per uno. Con le mutazioni sparse fra le viste quell'elenco non esiste, e nessuno
può dire di averlo esaminato tutto.

### Modello — l'SQL vive in un posto solo

Un modello per entità, la connessione iniettata dal costruttore, restituisce dati
grezzi. Non tocca la sessione, non conosce l'HTTP, non produce HTML.

```
class Entity
    __construct(db)
    getAll()      getById(id)      exists(name)
    insert(data)  update(id, data) delete(id)
```

Così una domanda sui dati ha sempre un solo posto dove ricevere risposta, e una
modifica allo schema un solo posto da cui propagarsi. E i modelli diventano la
parte del sistema che si può provare senza inventarsi mezzo mondo intorno. Le
tabelle di raccordo e di dettaglio le gestisce il modello padre.

### API — l'azione sta nell'URL

Un endpoint per entità. Si smista sul metodo HTTP **e** sulla forma dell'URL, mai
su un campo `action` nel corpo. I verbi di workflow diventano sotto-risorse:

```
GET    /api/entities
GET    /api/entities/{id}
POST   /api/entities
POST   /api/entities/{id}/send            # verbo di workflow
PUT    /api/entities/{id}/items/{item_id} # aggiornamento annidato
DELETE /api/entities/{id}
```

Risposta: `{ "success": true, "data": … }` oppure
`{ "success": false, "error": "messaggio" }`. I codici di stato significano
quello che significano: 200, 201, 400, 401, 403, 404, 405, 409. Lapalissiano,
no?

### Parametri legati, sempre, senza scorciatoie

Nessuna concatenazione di input in una query, mai, nemmeno «tanto è un numero».
Meglio ancora: fai in modo che il livello di accesso ai dati **rifiuti** una query
malformata invece di fidarsi della disciplina di chi scrive. La disciplina ha
giornate storte; un controllo a runtime no.

Vale anche in scrittura: una cancellazione o un aggiornamento senza `WHERE` li
rifiuta il livello dati, non se li ricorda l'autore.

### Prima chi sei, poi cosa puoi fare

La password non si conserva, né in chiaro né cifrata: si conserva la sua
**impronta**, calcolata da una funzione volutamente **lenta** e con un **seme
casuale diverso per ogni utente** (Argon2id, in mancanza bcrypt). La lentezza
qui è il requisito, non un difetto: è ciò che rende impraticabile provare
miliardi di password una dopo l'altra. Il seme — in gergo il *sale* — fa sì che
due persone con la stessa password abbiano impronte diverse, e manda al macero
le tabelle di impronte già calcolate. Dall'impronta non si torna indietro: al
login si ricalcola e si confronta, e la password in chiaro non la conosce
nemmeno il sistema.

Un errore di login non dice mai quale delle due metà era sbagliata, se il nome
utente o la password. I tentativi si contano per utenza **e** per indirizzo, con
un ritardo che cresce a ogni fallimento.

La sessione si rigenera al login e a ogni cambio di privilegio; il cookie è
`HttpOnly`, `Secure`, `SameSite`, e scade due volte: per inattività e in
assoluto.

Il **secondo fattore** (TOTP, RFC 6238) è obbligatorio per chi può cambiare i
permessi degli altri o portare dati fuori, ed è offerto a tutti gli altri. TOTP
e non SMS: un numero di telefono si porta via con una SIM swap, e l'operatore
telefonico non lavora per te. Il segreto sta cifrato, i codici di recupero sono
hashati come le password e valgono una volta sola.

Attento a cosa protegge: il secondo fattore difende la **credenziale**, non la
sessione. Dopo il login non serve più a niente — se il rischio è la sessione
rubata, la difesa è la rotazione e la scadenza, non un altro codice.

E qui torna la domanda dei principi: **da che parte cade?** Se il servizio del
secondo fattore non risponde, si entra lo stesso o non si entra? Non esiste la
risposta giusta, esiste quella scritta, decisa prima, con il compenso
dichiarato — un codice di recupero, una procedura fuori banda. Un secondo
fattore che si disattiva da solo quando il suo servizio è giù non era un
controllo: era un'etichetta.

### Il permesso si verifica due volte

La rotta dichiara chi può passare, e l'endpoint lo verifica di nuovo per conto
proprio. Sembra ridondante e non lo è: il giorno che qualcosa raggiunge quel file
per un'altra via — una riscrittura, un file servito direttamente, un refactoring
della tabella delle rotte — il secondo controllo è l'unico rimasto.

**L'autenticazione viene prima dell'autorizzazione.** «Questo utente può fare X?»
non è la domanda «esiste un utente?». Un controllo di ruolo senza il cancello di
autenticazione funziona per coincidenza, finché non smette.

### Il markup nella pagina, comportamento e stile fuori

Una pagina porta lo scheletro HTML e nient'altro: punti di aggancio, nessuna
definizione di funzione, nessuno stile in linea. Il comportamento sta nella
directory JavaScript, lo stile in quella CSS.

Non è ordine per il gusto dell'ordine. Il codice dentro una pagina sta **fuori da
ogni cancello che il progetto ha**: il linter non lo vede, la pipeline degli stili
non lo vede, la CI non lo controlla. In più viene rispedito a ogni caricamento
invece di stare in cache, e un valore del server interpolato dentro una stringa
JavaScript è una falla che l'escaping HTML non chiude.

Lo stato del server passa da un'interfaccia stretta e dichiarata: attributi
`data-*` per gli scalari, o un unico blocco JSON non eseguibile per i dati
strutturati — mai un tag del server dentro il corpo di una funzione.

### Integrità e cortesia non sono la stessa cosa

Il **lock ottimistico** è una garanzia: chi salva rimanda indietro la versione che
aveva letto, e se non coincide più il salvataggio viene rifiutato. Impedisce
davvero che due modifiche concorrenti si sovrascrivano.

L'**avviso** che qualcun altro ha quel record aperto è cortesia d'interfaccia:
migliora la vita, non garantisce niente, e non deve mai essere l'unica cosa fra i
tuoi dati e una sovrascrittura silenziosa. Confonderle è comodo, perché la
cortesia si vede e la garanzia no.

### La tracciabilità è dottrina, non funzionalità

Se serve sapere chi ha visto o cambiato cosa, quel registro va progettato insieme
allo schema e reso **non modificabile dall'applicazione stessa** — con i mezzi del
database, non con la buona volontà del codice. Un registro che il programma può
riscrivere documenta solo ciò che il programma vuole ammettere.

L'audit sta in una tabella centrale, scritta dal livello dati. Non sparpagliare
colonne `log_*` dentro le righe.

### Nessun passo di compilazione fra te e ciò che gira

Quando è possibile, ciò che leggi è ciò che viene eseguito. Non è nostalgia: ogni
trasformazione fra sorgente ed esecuzione è un posto in cui un difetto può
nascondersi, e un pezzo di infrastruttura che deve funzionare anche fra cinque
anni, quando nessuno si ricorderà né il come né il perché.

### La regola del VT100

Tutto ciò che serve per installare, aggiornare, ispezionare e riparare
l'applicazione si deve poter fare da un terminale a caratteri, su una
connessione lenta, senza motore grafico. Non è nostalgia: su un server vero la
grafica non c'è, e il giorno in cui serve entrare davvero sei collegato via
`ssh` da un posto scomodo, con qualcuno che aspetta.

- Schema e migrazioni sono file di testo, si caricano da riga di comando e si
  leggono senza un client.
- La configurazione è un file di testo, non una schermata da compilare.
- I log sono righe: un evento una riga, campi stabili, `grep`-abili. Un log che
  si legge solo dentro un cruscotto è un log che alle tre di notte non leggerai.
- Ogni manutenzione ha uno script che gira senza interazione e dice sullo
  standard output cosa ha fatto.
- La documentazione si legge con `less`: Markdown, 80 colonne, nessun diagramma
  che esiste solo dentro un browser. Se una spiegazione sta in piedi solo con
  un'immagine, di solito è la struttura sotto a essere troppo complicata.
- Nessuno strumento obbligatorio con interfaccia grafica. Se l'unico modo di
  fare una cosa è cliccarla, quella cosa non è ripetibile, non è automatizzabile
  e non è verificabile.

Lo metto qui anche se vale dal primo giorno: i progetti nascono scrivendo la
struttura del database su un foglio di carta bianca, fidati, non ti serve altro.
Poi le prove si fanno rigorosamente da riga di comando — ti scrivi gli statement
su un file di testo e lo carichi da lì. Non ti serve nessun programma tipo
DBeaver o altri mostri del genere, e nel frattempo impari un sacco di cose.

Il motivo vero però è un altro: il terminale non ti nasconde niente. Un client
grafico ti mostra il risultato che ha deciso di mostrarti, il terminale ti
mostra quello che è successo.

Non che lo strumento grafico sia il male, e non è vietato: è il pedale di
risonanza del pianoforte, quello che — si dice — copre le vergogne. Usalo pure,
sapendo che è esattamente quello che sta facendo. Un'interfaccia appoggiata
sopra dei file di testo va benissimo, ma tieni sempre presente che potrebbe
nasconderti qualcosa — e quel qualcosa tu lo vuoi vedere. Quella che diventa
**obbligatoria** ti toglie la composizione, e con la composizione se ne va la
verifica.

## Paradigma

Programmazione a oggetti da entrambe le parti: classi con responsabilità chiare
sul server, classi con `async/await` sul client. Non perché la OOP sia una virtù
in sé, ma perché «una cosa, un proprietario» ha bisogno di un posto dove stare.

## Standard di scrittura

### Qualunque linguaggio

- Indentazione: 4 spazi, niente tab.
- Classi `PascalCase`, metodi e variabili `camelCase`, costanti
  `UPPER_SNAKE_CASE`.
- Una classe per file, e il file porta il nome della classe.
- Visibilità sempre esplicita, dove il linguaggio ce l'ha.
- Tipi dichiarati dove il linguaggio lo permette.

### JavaScript

- `const` o `let`, mai `var`.
- `async/await` con `fetch`, mai catene di `.then()`.
- DOM costruito con `createElement()` e `textContent` — mai `innerHTML` con dati
  che vengono da fuori.
- Punto e virgola: sempre.
- Due classi per entità: `*View` per l'elenco, `*Form` per inserimento e modifica.

### SQL

- Parole chiave `MAIUSCOLE`; tabelle e colonne `snake_case`.
- Tabelle al plurale, chiave primaria `{entita}_id`, tabelle di raccordo
  `{padre}_{figlio}`, viste `v_{entita}`.
- Ordine delle colonne: chiave primaria, poi chiavi esterne, poi le colonne
  proprie dell'entità, e per ultimo — sempre — un flag di stato. Io lo chiamo
  `status` e lo uso per l'eliminazione logica: così non cancelli niente, che è
  anche cosa buona e giusta.
- Segnaposto con nome (`:id`) nel codice nuovo. Quelli posizionali, se per
  debolezza hai usato `?`, si migrano quando stai già toccando la query: niente
  commit di sola conversione, poco valore e rischio vero.
- Mai concatenare input dell'utente.
- **Un dato non è un numero solo perché è fatto di cifre.** In laboratorio un
  risultato arriva come `< 0.03`, come `assente`, come `tracce`: il numero è un
  caso del dominio, non il dominio. Lo stesso vale per codice fiscale, CAP e
  matricole, dove dichiararli interi ti mangia lo zero davanti. Quelli stanno a
  testo e il controllo lo fai nel codice, mi ringrazierai. Quando poi devi
  calcolare o disegnare un grafico, affianca una colonna numerica ricavata dal
  testo: la misura sta **accanto** a ciò che l'operatore ha davvero scritto, mai
  al posto suo. Le chiavi non c'entrano con questo discorso: primaria ed esterne
  sono numeriche, sempre.
- Le tabelle di convalida sono una manna dal cielo: `units (unit_id,
  description, status)`, `methods (method_id, description, status)`. Una riga
  sola per ogni cosa che si ripete, e tutto il resto del database la nomina.

### HTML e CSS

- Tag semantici. Attributi fra virgolette doppie. ID e classi in `kebab-case`.
- Una proprietà CSS per riga, i file dei componenti come sorgente, i file
  generati mai modificati a mano.

## Nomi dei file

- Nomi dei file `snake_case`, minuscoli. Plurale per le collezioni, singolare per
  la singola entità.
- I file di classe portano esattamente il nome della classe.
- I file dismessi si **spostano fuori dal docroot**, non si rinominano sul posto.
  Un sorgente rinominato è un sorgente servito come testo.

## Lingua

- Il codice — variabili, metodi, classi, commenti: inglese.
- Le etichette dell'interfaccia: la lingua di chi la usa.
- I commenti spiegano il **perché**, non il come. Il codice rende evidente il
  *come*; il ragionamento è l'unica cosa che non può contenere. Senza, la
  prossima persona — che a distanza di due anni sei tu — rifarà la strada da
  capo, oppure «semplificherà» via una difesa senza sapere che lo era.
- Quando una soluzione ha un buco noto e accettato, scrivilo dove sta la
  soluzione e **fissalo con un test**, così resta una decisione a verbale e non
  una sorpresa.

## Codifica

UTF-8 dappertutto: file, database, header HTTP, meta tag HTML. Niente BOM.

## Sicurezza (non negoziabile)

Sono regole, non funzionalità. Valgono dal primo giorno.

- **SQL injection** — Prepared statement sempre. Mai concatenare input.
- **XSS** — Escaping in uscita, lato server e lato client. Mai `innerHTML` con
  dati dell'utente.
- **Validazione** — Sul server. Quella lato client è per l'esperienza d'uso, mai
  per la sicurezza.
- **CSRF** — Token su ogni operazione che cambia lo stato.
- **Isolamento fra tenant** — Se utilizzi questa tecnica, ricordati che un
  tenant non deve mai raggiungere i dati di un altro. Ogni query filtra per
  l'organizzazione proprietaria.
- **File** — I file degli utenti fuori dal document root, serviti da un proxy
  autenticato. Il MIME reale si verifica dal contenuto, mai da quello che ha
  dichiarato il client.
- **Nessun path traversal** — Blocca `../` e i percorsi assoluti nell'input.
- **Log degli accessi** — Registra l'accesso alle risorse sensibili.
- **Separazione del document root** — Si serve solo la directory pubblica.

L'autenticazione non è in questo elenco perché ha una sezione sua qui sopra: una
regola scritta in due posti è una regola applicata in uno.

## Come documento

Tre documenti con tre orizzonti temporali diversi, perché mescolarli è il modo
sicuro di non tenerne aggiornato nessuno.

- **La consegna** — cosa è appena successo, cosa manca, dove sono le trappole.
  Dura giorni. Si **sovrascrive**, non si accumula: un documento di stato che
  cresce è un archivio, e un archivio non lo legge nessuno prima di cominciare.
- **Le decisioni** — il perché delle scelte non ovvie, in ordine cronologico, si
  aggiunge in fondo e non si riscrive. Dura quanto il progetto. È il documento
  che risponde a «perché diavolo è fatto così» senza che tu debba esserci.
- **La postura di sicurezza** — i controlli attivi e, nella stessa pagina, i
  **compromessi consapevoli**: cosa si è accettato, perché, cosa lo compensa e a
  quale condizione va rivisto.

Su quest'ultimo punto vale la pena essere espliciti, perché è la parte che si
tende a omettere: **un documento che dichiara solo ciò che funziona non è un
documento di sicurezza, è una brochure.** Il rischio residuo scritto nero su
bianco, con una data di revisione, è ciò che distingue una decisione presa da una
svista non ancora scoperta. E ti protegge: una scelta consapevole e motivata si
difende, una dimenticanza no.

Una regola sopra tutte: **un documento si giudica sulla densità, non sulla
lunghezza.** Una pagina in cui ogni riga è ancorata a qualcosa di vero vale più di
sei pagine di principi generici — comprese queste, il giorno in cui smettessero di
essere ancorate a qualcosa.

## Git

- Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `style:`,
  `test:`, `chore:`.
- Una modifica logica per commit.
- Un hook di pre-commit controlla sintassi, stile e lint. Una regola che nessuno
  fa rispettare è una preferenza.

## Versionamento

Versionamento semantico, `MAJOR.MINOR.PATCH`, con una sola fonte di verità nel
repository che l'applicazione legge a runtime — non un numero copiato in tre file.

| Componente | Quando si alza                                            |
|------------|-----------------------------------------------------------|
| MAJOR      | Rottura per chi usa il sistema, o migrazione incompatibile |
| MINOR      | Nuova funzionalità o irrobustimento, senza rotture         |
| PATCH      | Correzione, refactoring, documentazione                    |

Si alza **prima** del rilascio, una volta per rilascio, e si mette il tag.

---

## Quello che mi rifiuto di fare — ma forse perché sono figlio della mia generazione

Le negazioni dicono più delle affermazioni.

- **Niente framework** dove non serve. Un framework è un prestito: anticipa tempo
  oggi e chiede indietro un vincolo di versione, un ciclo di aggiornamenti e un
  modo di pensare. A volte conviene. Va scelto sapendo che si va in debito
  tecnico, un po' come quando usiamo Claude.
- **Nessun fallimento silenzioso.** Un errore inghiottito è un errore che si
  ripresenterà, più tardi e travestito. Un errore convertito in un valore
  plausibile è peggio: quello inghiottito non lascia niente, quello convertito
  lascia una bugia a forma di dato.
- **Nessuna sicurezza di facciata.** Un controllo che sembra esserci e non c'è è
  peggio di un controllo assente, perché consuma l'attenzione che avresti speso a
  guardarlo meglio. E non andare di fretta quando ci ragioni sopra.
- **Nessuna regola in due posti.** Se sta in due file, deciderà il caso quale dei
  due vince. E se stai per copiare una regola in un secondo file, il problema non
  è la copia: è che non hai ancora deciso di chi è.
- **Nessun documento che abbia bisogno di un'errata corrige per essere letto.**
  Se il manuale deve dire «ignora la sezione tre», la sezione tre va tolta.
- **Nessuna dipendenza aggiunta per risparmiare venti righe.** Ogni dipendenza è
  codice che non hai letto, che gira con i tuoi privilegi, e che qualcun altro
  aggiornerà secondo il proprio calendario.

---

## Dove non lo seguo ancora

Messi per iscritto, sembrano cose che ho sempre fatto. Non è vero — e il giorno in
cui questo documento smettesse di ammetterlo diventerebbe la brochure contro cui
mette in guardia qui sopra.

Tre di essi sono contraddetti dal mio stesso codice più vecchio. Lo so perché sono
andato a guardare, apposta, prima di pubblicare.

- **Permessi come livelli.** Il mio codice più vecchio confronta numeri —
  *role ≤ 3*, *role < currentRole*. Regge finché la realtà non presenta qualcuno che può fare
  A ma non B mentre il suo «superiore» può fare B ma non A, e da lì in poi ogni
  eccezione è un'altra condizione appiccicata. Solo il più recente dei miei
  progetti ragiona per capacità. Quella è una direzione, non una storia.
- **SQL fuori dal livello dati.** Nel più vecchio, le query stanno dentro le
  schermate che ne mostrano i risultati. Ogni modifica allo schema diventa una
  caccia, e niente si può provare senza costruirsi mezzo mondo intorno.
- **Mutazioni da una pagina.** Un POST di form gestito da una pagina, in mezzo a
  pagine che solo rendono. Una sola eccezione basta a perdere la proprietà che
  rendeva la regola utile: che l'elenco dei punti in cui lo stato cambia si possa
  leggere fino in fondo.

Niente di tutto questo ha una scadenza, e non prometto di sistemarlo. Sta scritto
qui perché un principio che nessuno ha mai pagato è soltanto una preferenza, e
perché chi legge il mio codice ha diritto di sapere quali parti difenderei e quali
semplicemente non ho ancora affrontato.

Infine, ricordiamoci di imparare, di migliorare, di avere una certa apertura di
mente, sempre.

---

*Giuseppe Costanzi — [github.com/1966bc](https://github.com/1966bc)*
