# fundamenta

> **Traduzione italiana di [`README.md`](README.md).** Le due versioni si
> modificano **nello stesso commit**: se una cambia senza l'altra è un difetto,
> non una svista da recuperare poi. In caso di divergenza fa fede l'inglese.
>
> Una regola scritta in due posti è una regola applicata in uno — vale anche
> per questo documento, e l'unico modo onesto di averne due è dire quale delle
> due comanda e quando devono muoversi insieme.

Come costruisco software, e perché.

Non è uno standard e non è un regolamento: è la struttura portante di quello
che scrivo — quello che resta uguale quando cambiano il progetto, il dominio e
il committente. Se un giorno ti trovi a leggere il mio codice, questo documento
è la risposta alla domanda «perché è fatto così».

È nato su applicazioni web scritte a mano, senza framework, con un database
relazionale sotto. Niente di quello che segue dipende da quel linguaggio o da
quel database.

---

## Quello in cui credo

Ogni principio qui sotto l'ho imparato sbagliando. Senza dire cosa è costato
impararlo, sarebbe solo un elenco.

### Un guasto non deve travestirsi da assenza

Una lettura che fallisce e restituisce «nessun risultato» trasforma un errore
in un fatto: la coda è vuota, la ricerca non ha trovato nulla, oggi non c'è
lavoro. È la bugia peggiore, perché non insospettisce nessuno — un errore
rumoroso lo si va a guardare, un elenco vuoto lo si crede.

Quando qualcosa va storto, dillo. Il silenzio non è robustezza, è un rinvio.

### Una regola scritta in due posti è una regola applicata in uno

Non perché la duplicazione sia inelegante: perché **diverge**. Le due copie
partono identiche, poi una viene corretta e l'altra no, e nessuno se ne accorge
finché non passa dalla porta sbagliata. Vale per il codice, per la validazione,
per la configurazione e — soprattutto — per la documentazione.

Il corollario scomodo: se stai per copiare una regola in un secondo file, il
problema non è la copia, è che non hai ancora deciso a chi appartiene.

### Distingui ciò che difendi da ciò che subisci

Metà di quello che sembra una scelta di architettura è la conseguenza di un
vincolo che non hai scelto: una macchina che non verrà aggiornata, un formato
che qualcun altro decide, una scadenza. Metà è invece una posizione, e la
difenderesti anche potendo fare diversamente.

Scriverle insieme fa mentire il documento sul perché, e chi legge non riesce
più a capire dove finisce la tua idea e dove comincia la tua situazione.
Tienile in due elenchi separati. Costa una riga e vale una carriera di
malintesi.

### Il flusso di controllo si legge, non si simula

Sequenza, selezione, iterazione bastano — è un teorema, non un'opinione. Niente
salti fuori dalla struttura, niente furbizie che il lettore debba eseguire nella
testa per capire dove si arriva.

Quando una funzione assume una forma che avrebbe bisogno di un disegno per
essere spiegata, la risposta è dare un nome a un suo pezzo, non aggiungere
un'etichetta.

### Sapere da che parte cade ogni controllo

Ogni difesa, quando si rompe, cade da una parte: blocca tutto oppure lascia
passare tutto. Non esiste la scelta neutra, esiste solo la scelta consapevole.

Un freno indisponibile che ferma il lavoro può fare più danni di quello che
previene; un controllo d'accesso che si spegne da solo quando il servizio è giù
non è un controllo. La stessa domanda, due risposte opposte, entrambe giuste nel
loro contesto. Quello che non è mai accettabile è **non essersela posta**, e
scoprire la risposta il giorno del guasto.

### Il ragionamento sta accanto al codice

Un commento che dice *cosa* fa la riga sotto è rumore: la riga lo dice meglio.
Un commento che dice **perché** è l'unica cosa che il codice non può contenere,
e senza di essa la prossima persona — che a distanza di due anni sei tu —
rifarà la strada da capo, oppure «semplificherà» via una difesa senza sapere che
lo era.

Vale anche per i limiti: quando una soluzione ha un buco noto e accettato,
scrivilo dove sta la soluzione e **fissalo con un test**, così resta una
decisione a verbale e non una sorpresa.

### Semplice prima, e non «per ora»

KISS, DRY, YAGNI non sono tre slogan, sono tre modi di dire la stessa cosa: la
complessità che aggiungi oggi la paga qualcun altro, ogni giorno, per tutta la
vita del sistema. Risolvi il problema di oggi. Il problema di domani ha
un'ottima probabilità di non presentarsi mai, e una certezza: se si presenta,
lo capirai meglio allora di adesso.

### Il minimo stupore

Il codice deve comportarsi come chi lo legge si aspetta. Nessun effetto
collaterale nascosto, nessuna funzione che fa una seconda cosa oltre a quella
che il nome promette. Un nome che mente è un difetto, anche quando il programma
funziona.

---

## Come costruisco un'applicazione web

Questa è la forma a cui torno, progetto dopo progetto. Non perché sia l'unica
possibile, ma perché ogni sua parte risponde a una delle idee qui sopra.

### Una porta sola

Tutte le richieste entrano da un unico punto d'ingresso, e la tabella delle
rotte sta in un file solo, leggibile per intero in una schermata. Se per sapere
quali URL esistono devi cercare per il progetto, il progetto ha già cominciato a
sfuggirti di mano.

### Le pagine mostrano, le API cambiano

Separazione netta e senza eccezioni: una pagina rende e non modifica nulla; ogni
modifica passa da una chiamata all'API. Niente POST di form, niente azioni
nascoste dentro una vista.

Il guadagno non è l'eleganza REST, è che **esiste un solo elenco di punti in cui
lo stato può cambiare**. Quell'elenco lo puoi leggere, contare, e verificare uno
per uno. Con le mutazioni sparse fra le viste, quell'elenco non esiste e nessuno
può dire di averlo esaminato tutto.

### L'SQL vive in un posto solo

Un modello per entità, la connessione iniettata dal costruttore, restituisce
dati grezzi. Non tocca la sessione, non conosce l'HTTP, non produce HTML.

Così una domanda sui dati ha sempre un solo posto dove essere risposta, e una
modifica allo schema ha un solo posto da cui propagarsi. E i modelli diventano
la parte del sistema che si può provare senza inventarsi mezzo mondo intorno.

### Parametri legati, sempre, senza scorciatoie

Nessuna concatenazione di input in una query, mai, nemmeno «tanto è un numero».
Meglio ancora: fai in modo che il livello di accesso ai dati **rifiuti** una
query malformata invece di fidarsi della disciplina di chi scrive. La disciplina
ha giornate storte; un controllo a runtime no.

### Il permesso si verifica due volte

La rotta dichiara chi può passare, e l'endpoint lo verifica di nuovo per conto
proprio. Sembra ridondante e non lo è: il giorno che qualcosa raggiunge quel
file per un'altra via — una riscrittura, un file servito direttamente, un
refactoring della tabella delle rotte — il secondo controllo è l'unico rimasto.

E i permessi sono **capacità, non gradi**. Una gerarchia lineare di ruoli
costringe a mentire non appena la realtà presenta qualcuno che può fare A ma non
B mentre il suo «superiore» può fare B ma non A. Chiedi *«questo utente può fare
questa cosa?»*, mai *«che grado ha?»*.

### Due cose diverse che sembrano la stessa: integrità e cortesia

Il **lock ottimistico** è una garanzia: chi salva rimanda indietro la versione
che aveva letto, e se non coincide più il salvataggio viene rifiutato. Impedisce
davvero che due modifiche concorrenti si sovrascrivano.

L'**avviso** che qualcun altro ha quel record aperto è cortesia d'interfaccia:
migliora la vita, non garantisce niente, e non deve mai essere l'unica cosa fra
i tuoi dati e una sovrascrittura silenziosa.

Confonderle è comodo, perché la cortesia si vede e la garanzia no.

### La tracciabilità è struttura, non funzionalità

Se serve sapere chi ha visto o cambiato cosa, quel registro va progettato
insieme allo schema e reso **non modificabile dall'applicazione stessa** — con i
mezzi del database, non con la buona volontà del codice. Un registro che il
programma può riscrivere documenta solo ciò che il programma vuole ammettere.

### Nessun passo di compilazione fra te e ciò che gira

Quando è possibile, ciò che leggi è ciò che viene eseguito. Non è nostalgia: è
che ogni trasformazione fra sorgente ed esecuzione è un posto in cui un difetto
può nascondersi, e un pezzo di infrastruttura che deve funzionare anche fra
cinque anni, quando nessuno ricorda come si rimetteva in piedi.

---

## Quello che mi rifiuto di fare

Le negazioni dicono più delle affermazioni.

- **Niente framework** dove non serve. Un framework è un prestito: anticipa
  tempo oggi e chiede indietro un vincolo di versione, un ciclo di
  aggiornamenti e un modo di pensare. A volte conviene. Va scelto sapendo che è
  un debito, non perché è quello che si fa.
- **Nessun fallimento silenzioso.** Vedi sopra: un errore inghiottito è un
  errore che si ripresenterà, più tardi e travestito.
- **Nessuna sicurezza di facciata.** Un controllo che sembra esserci e non c'è è
  peggio di un controllo assente, perché consuma l'attenzione che avresti speso
  a guardarlo meglio.
- **Nessuna regola in due posti.** Se sta in due file, deciderà il caso quale
  dei due vince.
- **Nessun documento che abbia bisogno di un'errata corrige per essere letto.**
  Se il manuale deve dire «ignora la sezione tre», la sezione tre va tolta.
- **Nessuna dipendenza aggiunta per risparmiare venti righe.** Ogni dipendenza è
  codice che non hai letto, che gira con i tuoi privilegi, e che qualcun altro
  aggiornerà secondo il proprio calendario.

---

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
bianco, con una data di revisione, è ciò che distingue una decisione presa da
una svista non ancora scoperta. E ti protegge: una scelta consapevole e motivata
si difende, una dimenticanza no.

Ultima cosa, che vale per tutto quanto sopra: **un documento si giudica sulla
densità, non sulla lunghezza.** Una pagina in cui ogni riga è ancorata a
qualcosa di vero vale più di sei pagine di principi generici — comprese queste,
il giorno in cui smettessero di essere ancorate a qualcosa.

---

## Dove non lo seguo ancora

Messi per iscritto, sembrano cose che ho sempre fatto. Non è vero — e il giorno
in cui questo documento smettesse di ammetterlo diventerebbe la brochure contro
cui mette in guardia due paragrafi più sopra.

Tre di essi sono contraddetti dal mio stesso codice più vecchio. Lo so perché
sono andato a guardare, apposta, prima di pubblicare.

- **Permessi come gradi.** Del mio codice più vecchio confronta numeri —
  *role ≤ 3*, *role < currentRole*. Regge finché la realtà non presenta qualcuno
  che può fare A ma non B mentre il suo «superiore» può fare B ma non A, e da lì
  in poi ogni eccezione è un'altra condizione appiccicata. Solo il più recente
  dei miei progetti ragiona per capacità. Quella è una direzione, non una
  storia.
- **SQL fuori dal livello dati.** Nel più vecchio, le query stanno dentro le
  schermate che ne mostrano i risultati. Ogni modifica allo schema diventa una
  caccia, e niente si può provare senza costruirsi mezzo mondo intorno.
- **Mutazioni da una pagina.** Un POST di form gestito da una pagina, in mezzo a
  pagine che solo rendono. Una sola eccezione basta a perdere la proprietà che
  rendeva la regola utile: che l'elenco dei punti in cui lo stato cambia si
  possa leggere fino in fondo.

Niente di tutto questo ha una scadenza, e non prometto di sistemarlo. Sta
scritto qui perché un principio che nessuno ha mai pagato è soltanto una
preferenza, e perché chi legge il mio codice ha diritto di sapere quali parti
difenderei e quali semplicemente non ho ancora affrontato.

---

*Giuseppe Costanzi — [github.com/1966bc](https://github.com/1966bc)*
