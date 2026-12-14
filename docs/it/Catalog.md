# Catalog

La sezione Catalog ha tre importanti funzionalità:

- Mostrare l’elenco degli asset installabili recuperati dai provider con i relativi prezzi e regioni associabili.
- Dare la possibilità all’amministratore del tenant di definire gli item utilizzabili successivamente per il provisioning.
- Dare la possibilità all’amministratore del tenant di definire gli item utilizzabili successivamente all’ interno delle simulazioni del modulo What If.

I prezzi recuperati, oltre a essere visibili all’interno del dettaglio dell’asset, vengono utilizzati per gli scenari What If e il calcolo dei
costi.

Per accedere alla funzionalità di Catalog, nel menu laterale a sinistra cliccare sulla voce “Catalog”: il menu si espande mostrando le pagine del modulo.

![Accesso a Catalog](assets/images/extract/media/image149.png)

A questo punto, l’utente si ritrova all’interno della pagina “Resources” .

Possiamo suddividere la funzionalità in 3 sezioni per specificarne il comportamento:

- Elementi di catalogo Movincloud (riquadro giallo nell’ immagine).
- Elementi di catalogo dei Providers (riquadro verde nell’ immagine).
- Servizi, reports e blueprint di catalogo Movincloud (riquadro rosso nell’ immagine).

Di seguito analizzeremo ogni gruppo di funzionalità separatamente.

![Catalogo della Movincloud](assets/images/extract/media/image150.png)

### Gestione Elementi di catalogo Movincloud

All’interno della pagina è sempre disponibile il campo di ricerca testuale, mentre gli altri filtri si aprono con il pulsante “Filters”; una volta impostati, cliccare sul pulsante “Search” per filtrare la lista dei risultati

![ Catalogo Movincloud filtrato](assets/images/extract/media/image151.png)

!!! warning "Associazione tra risorsa/SKU di catalogo Movincloud e risorsa/SKU di catalogo Provider"

    Per permettere al sistema il corretto calcolo dei costi è necessario che la risorsa o lo SKU di catalogo Movincloud contenga al suo interno un riferimento all' effettivo id che viene recuperato dal provider (come spiegato in questa sezione) in modo da sovrascrivere correttamente il costo della risorsa / SKU 

Accanto al pulsante “Search” è presente il pulsante che azzera i filtri e la tabella delle risorse.

Tra i filtri aperti dal pulsante “Filters” è presente la ricerca per tag.

Cliccare su di esso e selezionare un tag, a questo punto la tabella restituisce le risorse associate con il tag selezionato dall'utente.

In alto a destra, il pulsante “Distribution” mostra o nasconde due grafici a torta che riepilogano la distribuzione delle risorse per tipologia e tra confidenziali e non confidenziali.

#### Risorse e relazioni tra risorse

All’ interno della Movincloud è possibile configurare una risorsa di tipo “Relazione”, questa relazione consente di mappare le macchine dei vari provider per modificarne i costi e permetterne l’utilizzo nelle altre funzionalità(ad esempio per il calcolo dei costi)

!!! warning "Relazioni automatiche"

    Se all' interno del catalogo Movincloud è presente una risorsa di listino con l'indicazione dell UUID del provider ma senza relazione, la stessa verrà creata automaticamente e i costi verranno aggiornati di conseguenza.
    Dopo alcuni minuti la relazione sarà visibile anche all' interno del catalogo

Per accedere alla pagina delle relazioni, nel menu laterale sotto “Catalog” cliccare sulla voce delle risorse di catalogo Movincloud (“SCMP Resources”)

![Accesso alle risorse di catalogo Movincloud](assets/images/extract/media/image152.png)

Il campo di ricerca testuale è sempre disponibile, mentre gli altri filtri si aprono con il pulsante “Filters”:

- “Select Tag”: permette di cercare tramite i tag associati alle risorse.
- “Select type”: permette di cercare le risorse di una sola tipologia.

##### Export delle risorse

Per esportare l’elenco delle risorse del Catalogo presenti all’interno della lista, in alto a destra nella pagina cliccare sul pulsante “Export” e scegliere il formato

L’operatore avrà la possibilità di esportare la lista dei risultati in formato .csv e/o .json.

![Scaricare la lista di risultati](assets/images/extract/media/image153.png)

##### Funzionalità Aggiornamento Forzato del Catalogo

Attraverso la funzionalità di Force Sync, è possibile richiedere un aggiornamento del catalogo cliccando sul pulsante “Force Sync” in alto a destra nella pagina

![Funzionalità Force Sync](assets/images/extract/media/image154.png)

##### Creazione relazione di Catalogo

Per creare una risorsa sul Catalogo, in alto a destra nella pagina cliccare sul pulsante “Add Catalog Resource” .

![Opzione per aggiungere una risorsa](assets/images/extract/media/image155.png)

A questo punto, l’utente si ritrova all’interno della pagina in cui è possibile selezionare il tipo di risorsa da creare

![Selezione del tipo di risorsa da creare](assets/images/extract/media/image156.png)

Dal menu a tendina, selezionare il tipo di risorsa da creare (VM, STORAGE, NETWORK, K8S o SECURITY). Dopodiché, cliccare sul pulsante “Next”: il secondo passo propone l’elenco delle tassonomie disponibili per la tipologia scelta, con nome, descrizione e versione. Selezionandone una con la freccia sulla destra ci si ritrova all’interno della pagina di compilazione della risorsa; se per la tipologia scelta esiste una sola tassonomia il passo viene saltato automaticamente.

![Esempio di form per la creazione di una relazione](assets/images/extract/media/image157.png)

I singoli parametri da inserire nella sezione “Properties” vengono specificati nella tabella:

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Category | string | Inserire la categoria di appartenenza della risorsa | CAT0004BT |
| Price List Code\* | string | Inserire il codice identificativo del listino prezzi dal quale vengono ricavate le associazioni | PRC005DE |
| Confidential | boolean | Se abilitato indica che la risorsa è di tipo confidenziale | false |
| Description | string | Inserire una descrizione libera della risorsa | Low end machine |
| Name\* | string | Inserire il nome della risorsa | 8Core16GB- small |
| Operating System\* | string | Inserire il sistema operativo della risorsa | Ubuntu 22.04 LTS |
| RAM(GiB)\* | integer | Inserisci qui la quantità in GiB utilizzate dalle macchine inserite nella relazione | 16 |
| vCPUs\* | integer | Inserisci qui il numero di vCPU utilizzate dalle macchine inserite nella relazione | 8 |

I campi elencati sono quelli della tassonomia delle VM di catalogo: scegliendo un altro tipo di risorsa la sezione “Properties” propone i campi previsti dalla tassonomia corrispondente.

All’interno della pagina di creazione della risorsa , compilare tutti i campi della sezione “Properties”. Dopo aver fatto ciò, selezionare uno o più tag per il campo “Add Movincloud tag…” e compilare delle note all’interno della sezione “Tags & Note”

![Sezione tag e note](assets/images/extract/media/image158.png)

All’interno della sezione “Relations”, aprire la sezione a sinistra: la tabella “Resources that can be added” si filtra con il campo “Search by name”, con il menu “System Type” e, per le VM, con i menu “CPUs” e “RAM”

Una volta individuata la risorsa da associare, cliccare sul pulsante “+” in corrispondenza della riga: la risorsa viene spostata nella parte sinistra della pagina. Il pulsante “-” accanto a una risorsa già associata la rimuove dalla relazione.

È possibile aggiungere una sola risorsa per tipologia di provider: se l’utente prova a inserire un'altra risorsa dello stesso provider compare un messaggio che lo segnala.

!!! info "Eccezioni al limite di una risorsa per provider"

    Per i sottosistemi VMware il limite vale per singolo sottosistema, quindi è possibile associare le risorse di più vCenter; per le risorse di tipo K8S il limite non viene applicato. Il numero massimo di risorse associabili dipende comunque dalla tassonomia della risorsa.

![Selezione del provider per associare le risorse](assets/images/extract/media/image159.png)

Possiamo effettuare una associazione “singola” inserendo in questa sezione una sola macchina, in questo modo il sistema ci permette di selezionare manualmente, nella sezione “Cost” in basso , un prezzo personalizzato da associare alla risorsa. Per farlo bisogna selezionare l’intervallo di fatturazione (orario, giornaliero, settimanale, mensile) e inserire a destra il costo relativo al periodo selezionato.

![Sezione costi delle relazioni](assets/images/extract/media/image160.png)

La sezione “Cost” resta compilabile anche associando più risorse, ma il prezzo personalizzato ha senso solo per l’associazione singola: con più risorse in relazione i costi applicati sono definiti dalle percentuali configurate nei sottosistemi.

![Risorse associate alla risorsa Movincloud](assets/images/extract/media/image161.png)

Una volta inserite le risorse in relazione, nella sezione ‘Relations Chart’ si creerà automaticamente un diagramma illustrativo.

![Creazione automatica del Relation Chart](assets/images/extract/media/image162.png)

Infine, in basso a destra, cliccare sul pulsante “Save” per salvare le modifiche. Apparirà un banner in basso che avvisa l’utente dell’avvenuta creazione della risorsa, e viene reindirizzato nella pagina contenente la lista di risorse.

##### Utilizzo della tabella di Catalogo

###### Visualizzazione riepilogo Risorsa

Per visualizzare i dati di una risorsa di Movincloud, nella pagina “Resources” di Catalog, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul record di interesse, apparirà una finestra che riporta piccole informazioni della risorsa individuata: Sistema, Nome, Taglia, Data aggiornamento, RAM e CPU come presente nell’immagine seguente.

![Dettaglio rapido delle risorse di catalogo](assets/images/extract/media/image163.png)

###### Visualizzazione delle relazioni di Catalogo

Per visualizzare i dati di una risorsa di Movincloud, nella pagina “Resources” di Catalog, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Show” .

![Accesso alla risorsa in modalità view](assets/images/extract/media/image164.png)

Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità view, nel quale potrà visualizzare i dati ma non potrà modificarli .

![Dettaglio completo delle risorse di catalogo](assets/images/extract/media/image165.png)

Il dettaglio di una risorsa è suddiviso in varie sezioni:

- Details.
- Properties.
- Tags & Notes.
- Relations.
- Cost, se presente
- Relations Chart.

![Sezione proprietà degli elementi del catalogo](assets/images/extract/media/image166.png)

![Sezione Tags & Note degli elementi del catalogo](assets/images/extract/media/image167.png)

![Sezione delle relazioni del catalogo Movincloud](assets/images/extract/media/image168.png)

![Sezione Relations Chart delle risorse](assets/images/extract/media/image169.png)

In basso a destra, cliccare sul pulsante “Close”. L’utente verrà reindirizzato nella pagina “Resources” di Catalog.

###### Modifica delle relazioni di Catalogo

Per modificare una risorsa di Movincloud, nella pagina “Resources” di Catalog, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Edit”.

![Accesso alla risorsa in modalità edit](assets/images/extract/media/image170.png)

Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità edit, a differenza della modalità ‘Show’ in quella ‘Edit’ è possibile modificare le sezioni Properties, Tags & Notes, Relations e Cost.

In basso a destra, cliccare sul pulsante “Save”. A questo punto, in basso apparirà un banner che avvisa l’utente dell’avvenuto aggiornamento della risorsa.

Inoltre, l’utente verrà reindirizzato nella pagina “Resources” di Catalog.

![Modifica della relazione](assets/images/extract/media/image171.png)

###### Eliminazione delle relazioni di Catalogo

Per eliminare una risorsa di Movincloud, nella pagina “Resources” di Catalog, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Delete”.

![Eliminazione di una risorsa](assets/images/extract/media/image172.png)

Fatto ciò, appare una modale in cui è necessario cliccare sul pulsante “Remove” per confermare l’eliminazione della risorsa

![Conferma eliminazione della risorsa](assets/images/extract/media/image173.png)

#### Risorse e relazioni tra SKU

All’ interno della Movincloud è possibile configurare una risorsa di tipo “SKU Movincloud”, questa relazione consente di mappare gli SKU ricevuti dai provider per poterne definire i costi e l’unità di misura visualizzata nel sistema.

Per accedere alla pagina degli SKU, nel menu laterale sotto “Catalog” cliccare sulla voce degli SKU Movincloud (“SCMP SKUs”)

![Accesso agli SKU Movincloud](assets/images/extract/media/image174.png)

In alto è presente una sezione filtri che permette la ricerca per:

- il campo di ricerca: permette di inserire un testo libero per la ricerca.
- “Select Tag”: permette di cercare tramite i tag associati alle risorse.
- “Select Service Name”: permette la ricerca tramite nome del servizio.

##### Export delle risorse di catalogo

Per esportare l’elenco delle risorse del Catalogo presenti all’interno della lista, sempre all’interno della pagina degli SKU Movincloud, in alto a destra cliccare sull'hamburger menu, e poi cliccare su “Export” .

L’operatore avrà la possibilità di esportare la lista dei risultati in formato .csv e/o .json.

![Scaricare la lista di risultati](assets/images/extract/media/image153.png)

##### Creazione relazione di Catalogo SKU

Per creare una risorsa sul Catalogo, sempre all’interno della pagina degli SKU Movincloud, in alto a destra cliccare sull'hamburger menu, e poi cliccare su “Add Catalog Resource”.

![Opzione per aggiungere una risorsa “SKU”](assets/images/extract/media/image175.png)

A questo punto, l’utente si ritrova all’interno della pagina di creazione di una risorsa ”SKU”, cliccare sugli accordion presenti in pagina per visualizzarne i dettagli.

![Pagina di creazione “SKU”](assets/images/extract/media/image176.png)

Nella sezione “Properties”  compilare tutti i campi definiti nella tabella.

Vengono indicati con \* i parametri obbligatori

|**Nome**      | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Price list code | string |Inserire il codice identificativo del  listino prezzi dal quale vengono ricavate le associazioni | PRI002FG |
| description | string  | Inserire una descrizione libera dello sku | This sku is the basic vm on this provider |
| name \* |string |Inserire il nome dello SKU  |Simple vm sku |
| Service name  | string  | Inserire il nome del servizio correlato allo SKU  | inserire il nome del servizio |
| unit  | string  | Inserire un testo che verrà utilizzato come “unità di misura” visualizzata su tutte le funzionalità | MB/hour |
| Unit conversion Expression \* | string  |Inserire la formula di conversione tra il valore ricevuto dal provider e il valore che verrà utilizzato nella Movincloud (conversione tra unità di misura del provider e unità di misura indicata nella relazione SKU) “$var” indica il valore ricevuto dal provider | $var * 24 / 100 |

![Compilazione dei campi, selezione Properties](assets/images/extract/media/image177.png)

Dopo aver inserito la formula di conversione è necessario cliccare sul pulsante “Test expression” per verificarne la correttezza.

Se è stata inserita correttamente il pulsante diventerà di colore verde con scritto “Test OK”, in caso contrario diventerà rosso con scritto “Test failed” e il campo della formula verrà segnalato come non valido, inibendo il salvataggio della relazione.

![Conferma della formula di conversione](assets/images/extract/media/image178.png)

Successivamente, selezionare uno o più tag per il campo “Add Movincloud tag…” e compilare delle note all’interno della sezione “Tags & Note”.

Nella sezione “Relation” è possibile selezionare uno o più SKU provenienti dai vari cataloghi dei provider, per relazionarli tra loro e unificarne i costi, per farlo cliccare nella sezione “Composition” sulla sinistra, verrà aperta una sezione scura dove , tramite la tecnica del drag and drop possiamo spostare gli SKU disponibili nella sezione destra .

Nella sezione destra è possibile utilizzare i filtri per visualizzare solo i risultati pertinenti. I filtri disponibili sono: il provider d’origine , il nome del servizio e un campo di testo libero (in giallo nell’ immagine).

!!! info "Nota"
    Le immagini che seguono non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

![Drag and drop Relazioni SKU](assets/images/extract/media/image179.png)

Una volta inserite le risorse in relazione, nella sezione ‘Relations Chart’ si creerà automaticamente un diagramma illustrativo .

![Creazione automatica del Relation Chart](assets/images/extract/media/image180.png)

Infine, cliccare il pulsante salva per confermare la creazione della relazione SKU, al termine si torna nella pagina contenente la lista di relazioni SKU dove potremo trovare all’ interno della lista la nuova
relazione.

##### Utilizzo della tabella del Catalogo

###### Visualizzazione riepilogo Risorsa di catalogo

Per visualizzare i dati di una risorsa SKU, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul record di interesse, apparirà una finestra che riporta piccole informazioni della risorsa individuata: Sistema, Nome, Taglia, Data aggiornamento, nome e servizio come presente nell’immagine seguente .

![Dettaglio rapido delle risorse SKU](assets/images/extract/media/image181.png)

###### Visualizzazione delle relazioni nel Catalogo

Per visualizzare i dati di una risorsa SKU, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Show” .

![Accesso alla risorsa in modalità view](assets/images/extract/media/image182.png)

Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità view, nel quale potrà visualizzare i dati ma non potrà modificarli .

![Dettaglio completo delle risorse di catalogo](assets/images/extract/media/image183.png)

Il dettaglio di una risorsa è suddiviso in varie sezioni:

- Details.
- Properties.
- Tags & Notes : ove nel campo “Provider Tags…” non è possibile selezionare un tag, in quanto si ottiene automaticamente dal sottosistema a cui appartiene; il campo “Add Movincloud Tag…” permette di selezionare dei tag da un elenco o inserirne uno manualmente; nel campo Notes è possibile inserire una nota testuale .
- Relations: ove presenti gli sku di provider in relazione .
- Cost.
- Relations Chart .

![Sezione proprietà degli elementi SKU di catalogo](assets/images/extract/media/image184.png)

![Sezione Tags & Note degli elementi SKU di catalogo](assets/images/extract/media/image185.png)

!!! info "Nota"
    Le immagini che seguono non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

![Sezione delle relazioni degli SKU di catalogo](assets/images/extract/media/image186.png)

![Sezione Relations Chart delle risorse](assets/images/extract/media/image169.png)

In basso a destra, cliccare sul pulsante “Close”. L’utente verrà reindirizzato nella pagina contenente la lista delle risorse

###### Modifica delle relazioni del Catalogo

Per modificare una risorsa SKU, nella pagina degli SKU Movincloud, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Edit”.

![Accesso alla risorsa in modalità edit](assets/images/extract/media/image170.png)

Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità edit, a differenza della modalità ‘Show’ in quella ‘Edit’ è possibile modificare i parametri delle risorse

###### Eliminazione delle relazioni SKU di Catalogo

Per eliminare una risorsa SKU di catalogo, nella lista delle risorse, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Delete” .

![Eliminazione di una risorsa SKU](assets/images/extract/media/image172.png)

Fatto ciò, appare una modale in cui è necessario cliccare sul pulsante “Remove” per confermare l’eliminazione della risorsa .

![Conferma eliminazione della risorsa](assets/images/extract/media/image173.png)


### Gestione elementi di catalogo dei Provider

All’interno del Modulo Catalog è possibile visualizzare la lista ed i dettagli delle “size” disponibili sui vari provider configurati sulla Movincloud sia per le singole risorse (VM, STORAGE, NETWORK, K8S, SECURITY) che per i gruppi di risorse “SKU”.

#### Risorse

Per visualizzare la lista di risorse disponibili per un provider, nel menu laterale sotto “Catalog” aprire la voce che raggruppa i cataloghi dei provider (“Cloud Resources”) e selezionare uno dei provider disponibili, le funzionalità disponibili nelle pagine dei diversi provider sono identiche.

![Risorse del catalogo dei providers](assets/images/extract/media/image196.png)

Anche in queste pagine, in alto a destra, il pulsante “Distribution” mostra o nasconde i due grafici che riepilogano la distribuzione delle risorse.

##### Export dei tagli del Provider

Per esportare l’elenco delle risorse del Catalogo visualizzate in pagina, in alto a destra cliccare sul pulsante “Export” e scegliere il formato .

L’operatore avrà la possibilità di esportare la lista dei risultati in formato .csv e/o .json.

![Esportazione dei risultati](assets/images/extract/media/image197.png)

##### Funzionalità Aggiornamento Forzato del Catalogo e costi

È possibile forzare il sistema affinché dopo qualche minuto, vengano aggiornate automaticamente tutte le “size” e i relativi costi associati, per farlo, cliccare in alto a destra sul pulsante “Force Sync” .

![Funzionalità Force Sync](assets/images/extract/media/image198.png)

##### Filtri delle risorse

Viene data la possibilità all’ utente di filtrare le liste di risorse visualizzate, il campo di ricerca testuale è sempre disponibile mentre gli altri filtri si aprono con il pulsante “Filters”, i filtri disponibili sono:

- il campo di ricerca: permette di cercare le risorse con un testo libero.
- “Select type”: permette di cercare le risorse di una sola tipologia specifica.
- “Select Tag”: permette di cercare tutte le risorse che contengono un tag specifico.

Dopo aver inserito uno o più filtri cliccare il pulsante “Search” per effettuare la ricerca; accanto è presente il pulsante che azzera i filtri.

![Filtri del Catalogo](assets/images/extract/media/image199.png)

##### Visualizzazione Riepilogo Risorsa

Per visualizzare l’anteprima di una risorsa in corrispondenza di una risorsa cliccare sul record di interesse, apparirà una modale che riporta le informazioni generali della risorsa individuata, tra cui: Sistema, Nome, Taglia , Data aggiornamento , RAM e CPU come presente nell’immagine seguente .

![Dettaglio rapido delle risorse di catalogo](assets/images/extract/media/image200.png)

##### Visualizzazione dei dettagli delle Risorse

Per visualizzare i dati di una risorsa, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Show” .

![Accesso alla risorsa in modalità view](assets/images/extract/media/image201.png)

Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità view, nel quale potrà visualizzare i dati ma non potrà modificarli

![Dettaglio Risorsa dal Modulo Catalog](assets/images/extract/media/image202.png)

In alto è riportato il riepilogo della risorsa (sistema, nome, taglia e data di aggiornamento); sotto, il dettaglio è suddiviso nelle sezioni:

- Properties
- Tags & Notes
- Costs
- Relations Chart, se la risorsa è associata a una risorsa di catalogo Movincloud

Nella sezione “Costs”, sotto la voce “Cost preview”, è possibile selezionare prima la Regione e poi il prezzo da applicare, per ottenere una preview dei costi relativi alla risorsa selezionata; se il provider espone delle zone per quella regione, tra i due passi viene chiesta anche la Zona. Quando per la regione scelta non sono disponibili prezzi viene mostrato un messaggio che lo segnala.

![Sezione costi della risorsa](assets/images/extract/media/image203.png)

In basso a destra, cliccare sul pulsante “Close” per tornare alla lista.

#### Risorse “On-Premise”

La gestione del catalogo risorse nei sistemi on-premise varia significativamente, risultando specifica per ogni sistema. In alcuni casi, la funzionalità di catalogo è assente, mentre in altri è disponibile ma non consente il recupero automatico delle risorse.

Viene data la possibilità all’ utente di definire un catalogo “Cloud” personalizzato direttamente nella Movincloud, in questo modo successivamente sarà possibile aggiungere nelle relazioni delle risorse di “Catalogo Movincloud” le risorse create.

Per farlo è necessario prima accedere alla pagina delle risorse di catalogo di un provider on-premise, nello specifico prendiamo come esempio “VMWare” selezionando la voce “VMWare” nel gruppo dei cataloghi dei provider; le voci effettivamente proposte dipendono dai provider configurati sull’ambiente

![Accesso al catalogo On-premise](assets/images/extract/media/image204.png)

All’ interno della pagina, in alto sulla destra sopra la barra dei filtri, cliccare sul pulsante “Add Catalog Resource”: in questo modo verremo reindirizzati alla pagina, specifica per provider, di creazione della risorsa di catalogo.

![Creazione nuova risorsa](assets/images/extract/media/image205.png)

A questo punto, l’utente si ritrova all’interno della pagina in cui è possibile selezionare il tipo di risorsa da creare .

![Selezione del tipo di risorsa da creare](assets/images/extract/media/image156.png)

Dal menu a tendina, selezionare il tipo di risorsa da creare (VM, STORAGE, NETWORK, K8S o SECURITY). Dopodiché, cliccare sul pulsante “Next”: il secondo passo propone l’elenco delle tassonomie disponibili per la tipologia scelta, con nome, descrizione e versione. Selezionandone una con la freccia sulla destra ci si ritrova all’interno della pagina di compilazione della risorsa; se per la tipologia scelta esiste una sola tassonomia il passo viene saltato automaticamente.

![Esempio di form per la creazione di una risorsa](assets/images/extract/media/image157.png)

All’ interno di questa pagina , dopo aver aperto le sezioni disponibili, inserire tutti i parametri necessari, nella sezione “Cost” in basso, sarà possibile aggiungere un prezzo personalizzato da associare alla risorsa. Per farlo bisogna selezionare l’intervallo di fatturazione (orario, giornaliero, settimanale, mensile) e inserire a destra il costo relativo al periodo selezionato.

![Sezione costi delle risorse](assets/images/extract/media/image160.png)

#### SKU dei Provider

Per visualizzare la lista degli sku disponibili per un provider, nel menu laterale sotto “Catalog” aprire la voce che raggruppa gli SKU dei provider (“CSP SKUs” o “Cloud SKUs” a seconda dell’ambiente) e selezionare uno dei provider disponibili, le funzionalità disponibili nelle pagine dei diversi provider sono identiche. I cataloghi SKU dei provider sono previsti per Azure, Google e Oracle.

![Risorse del catalogo dei providers](assets/images/extract/media/image206.png)

##### Export dei tagli del Provider disponibili

Per esportare l’elenco delle risorse del Catalogo visualizzate in pagina, in alto a destra cliccare sull'hamburger menu, e poi cliccare su “Export”.

L’operatore avrà la possibilità di esportare la lista dei risultati in formato .csv e/o .json.

![Esportazione dei risultati](assets/images/extract/media/image197.png)

##### Filtri delle risorse visualizzate

Viene data la possibilità all’ utente di filtrare le liste di risorse visualizzate, il campo di ricerca testuale è sempre disponibile mentre gli altri filtri si aprono con il pulsante “Filters”, i filtri disponibili sono:

- il campo di ricerca: permette di cercare le risorse con un testo libero.
- “Select Service Name”: permette di cercare le risorse relative ad una sola tipologia di servizio.
- “Select Tag”: permette di cercare tutte le risorse che contengono un tag specifico.

Dopo aver inserito uno o più filtri cliccare il pulsante “Search” per effettuare la ricerca; accanto è presente il pulsante che azzera i filtri.

![Filtri del Catalogo](assets/images/extract/media/image207.png)

##### Visualizzazione Riepilogo Risorsa di catalogo

Per visualizzare l’anteprima di una risorsa in corrispondenza di una risorsa cliccare sul record di interesse, apparirà una modale che riporta le informazioni generali della risorsa individuata, tra cui: Sistema, Nome, Taglia , Data aggiornamento , nome del servizio

![Dettaglio rapido delle risorse di catalogo](assets/images/extract/media/image208.png)

##### Visualizzazione dei dettagli delle Risorse nel catalogo

Per visualizzare i dati di una risorsa, in corrispondenza di una risorsa cliccare sul kebab menu e poi cliccare su “Show” . Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina della risorsa in modalità view, nel quale potrà visualizzare i dati ma non potrà modificarli

![Accesso alla risorsa in modalità view](assets/images/extract/media/image201.png)

![Dettaglio Risorsa dal Modulo Catalog](assets/images/extract/media/image209.png)

In alto è riportato il riepilogo della risorsa (sistema, nome, taglia e data di aggiornamento); sotto, il dettaglio è suddiviso nelle sezioni:

- Properties
- Tags & Notes
- Costs
- Relations Chart, se la risorsa è associata a una risorsa di catalogo Movincloud

Nella sezione “Costs”, sotto la voce “Cost preview”, è possibile selezionare prima la Regione e poi il prezzo da applicare, per ottenere una preview dei costi relativi alla risorsa selezionata; se il provider espone delle zone per quella regione, tra i due passi viene chiesta anche la Zona. Quando per la regione scelta non sono disponibili prezzi viene mostrato un messaggio che lo segnala.

![Sezione costi della risorsa](assets/images/extract/media/image203.png)

In basso a destra, cliccare sul pulsante “Close” per tornare alla lista.

### Gestione elementi “Servizi e Blueprint”

#### Servizi

Per accedere alla funzionalità dei “Services”, nel menu laterale cliccare su “Catalog” e poi sulla voce “Services”.

![Accesso ai "Services"](assets/images/extract/media/image210.png)

Nella pagina “Services” viene visualizzata una lista di componenti denominati “Card” .

Ogni card fa riferimento ad un tipo di servizio specifico.

![Pagina dei servizi](assets/images/extract/media/image211.png)

##### Filtri della pagina “Services”

Per facilitare l’utente nella ricerca di un servizio specifico è stata inserita, sopra le card, una barra di filtri, all’ interno possiamo trovare tre filtri combinabili:

- il campo di ricerca “Search a service…”: inserendo un testo in questo campo la lista di servizi verrà aggiornata per mostrare i servizi che riportano nel titolo o nella descrizione il testo inserito.(di colore arancione nell’ immagine).
- “Categories”: è possibile filtrare la lista per una o più categorie di servizi, la categoria viene inserita manualmente in fase di creazione del servizio (in verde nell’ immagine).
- “Tags”: è possibile selezionare uno o più tag per visualizzare solo i servizi che sono stati configurati con il tag (in rosso nell’ immagine).

Utilizzando i filtri in combinazione tra loro, sarà possibile visualizzare i soli servizi che soddisfano tutte le condizioni specificate. In altre parole, la query restituirà solo i servizi che coincidono con tutti i criteri impostati.

![Filtri disponibili](assets/images/extract/media/image212.png)

##### Creazione Services

Dalla pagina “Services”, in alto a destra, cliccare sul pulsante “Add Service” per creare un nuovo servizio.

![Accesso al form di creazione del Service](assets/images/extract/media/image213.png)

All’interno della pagina di creazione è necessario selezionare una tipologia di servizio utilizzando il campo "Service Type” per visualizzarne i parametri obbligatori

![Selezione della tipologia di servizio](assets/images/extract/media/image214.png)

Nei prossimi paragrafi analizzeremo nel dettaglio le singole tipologie di servizi.

###### Servizi “Standard”

La prima tipologia di servizi disponibile per la Movincloud sono i servizi “Standard”, questi servizi sono nativamente integrati nel sistema e il loro funzionamento non può essere modificato dall'utente.

Lista dei servizi offerti:

- CosmosDb Cassandra SQL
- CosmosDb Core SQL
- CosmosDb Mongo
- Kafka 3.2.1 on Ubuntu 20.04 LTS
- Kafka 3.2.1 on Ubuntu 22.04 LTS
- Mongo DB 5.0 on Ubuntu 20.04 LTS
- Mongo DB 6.0 on Ubuntu 20.04 LTS
- Mongo DB 6.0 on Ubuntu 22.04 LTS
- MySQL DB 8.0 on Ubuntu 20.04 LTS
- MySQL DB 8.0 on Ubuntu 22.04 LTS
- PostgreSQL 14 on Ubuntu 20.04 LTS
- PostgreSQL 14 on Ubuntu 22.04 LTS
- Redis DB 7.0 on Ubuntu 20.04 LTS
- Redis DB 7.0 on Ubuntu 22.04 LTS

!!! info "Tipologia non più proposta in creazione"

    Il campo “Service Type” non propone più la tipologia “Standard Service”: i servizi standard già presenti in catalogo restano utilizzabili e modificabili, mentre i nuovi servizi vanno creati con una delle tipologie descritte nei paragrafi seguenti.

I campi della sezione properties di questi servizi sono:

- “Categories”: inserire un testo libero nel campo e selezionare dalla dropdown una categoria già configurata oppure è possibile aggiungere una nuova categoria cliccando il pulsante “+” nella dropdown (in arancione nella pagina).
- “Name”: il nome del servizio che sarà visualizzato nella card corrispondente.
- “Description”: la descrizione del servizio che verrà mostrata nella card relativa.
- “Upload File”: cliccando questo controllo sarà possibile selezionare dal proprio PC un file di tipo “immagine” che verrà visualizzato nella card del servizio.
- “Related Software”: in questa sezione è possibile selezionare uno o più software “Standard” che verranno poi utilizzati in fase di provisioning.

![Aggiunta nuova categoria](assets/images/extract/media/image215.png)

Una volta inseriti tutti i dati, in basso a destra sono disponibili “Save draft”, che salva la versione come bozza, e “Save and publish”, che la pubblica rendendola utilizzabile in fase di provisioning; dopo il salvataggio l’utente viene reindirizzato nella lista dei servizi disponibili.

###### Servizi “IaC”

Viene data la possibilità all’ utente di definire dei servizi “IaC” tramite inserimento di un file zip con all’ interno tutti i file necessari per l’esecuzione.

In questo caso specifico il sistema Movincloud viene utilizzato solo per salvare il servizio e lanciarne l’esecuzione tramite l’IaC Engine, non è quindi possibile effettuare un controllo sulla correttezza del processo, che dovrà essere gestito dall'utente.

Scegliendo la tipologia “IaC service” viene proposto un secondo campo, “IaC tool”, con lo strumento da utilizzare: Terraform, Ansible, Bicep, Kubernetes e Helm. I primi quattro sono descritti di seguito, mentre a Helm è dedicato un paragrafo a parte perché richiede parametri propri.

**1. Ansible:**

- **Orchestrazione di server e applicazioni:** Ansible automatizza la configurazione e la gestione di server e applicazioni su diverse piattaforme.

- **Esegue playbook YAML:** Ansible utilizza playbook YAML per definire le istruzioni da eseguire sui server.

- **Non richiede agent:** Ansible è agentLess, non richiede l'installazione di software sui server da gestire.

**2. Bicep:**

- **Linguaggio DSL per Azure:** Bicep è un DSL specifico per Azure che facilita la definizione di infrastruttura come codice.

- **Crea modelli ARM:** Bicep traduce i file in modelli ARM (Azure Resource Manager) che Azure utilizza per creare le risorse.

- **Si integra con Azure DevOps:** Bicep si integra con Azure DevOps per la gestione del ciclo di vita.

**3. Kubernetes:**

- **Orchestrazione di container:** Kubernetes è la piattaforma leader per l'orchestrazione di container su larga scala.

- **Automatizza la distribuzione e la gestione:** Kubernetes automatizza la distribuzione, il ridimensionamento e la gestione di container in cluster.

- **Offre un ecosistema di strumenti:** Kubernetes offre un ricco ecosistema di strumenti e librerie per la gestione dei container.

**4. Terraform:**

- **Infrastructure as Code:** Terraform è un tool open source per la gestione dell'infrastruttura come codice.

- **Definisce l'infrastruttura in file HCL:** Terraform utilizza file di configurazione HCL per definire l'infrastruttura desiderata.

- **Supporta diversi provider:** Terraform supporta un'ampia gamma di provider cloud e on-premise.

**In sintesi:**

- **Ansible:** Ideale per automatizzare la configurazione di server e applicazioni.

- **Bicep:** Ottimo per definire l'infrastruttura su Azure in modo leggibile.

- **Kubernetes:** Potente strumento per l'orchestrazione di container su larga scala.

- **Terraform:** Flessibile per gestire l'infrastruttura su più cloud provider o on-premise

Ogni servizio nasce con un numero di versione, proposto nel campo “Version” in alto nella pagina.

Nella configurazione dei servizi “IaC” possiamo individuare una sezione comune, presente anche nelle altre tipologie, composta dai parametri:

- “Categories”: inserire un testo libero nel campo e selezionare dalla dropdown una categoria già configurata oppure è possibile aggiungere una nuova categoria cliccando il pulsante “+” nella dropdown.
- “Name”: il nome del servizio che sarà visualizzato nella card corrispondente.
- “Description”: la descrizione del servizio che verrà mostrata nella card relativa.
- “Tags”: uno o più tag con cui il servizio potrà poi essere filtrato nella pagina “Services”.
- “Release notes”: testo libero che descrive cosa cambia in questa versione del servizio.

![Parametri generali dei "servizi IaC"](assets/images/extract/media/image216.png)

Dopo aver scelto lo strumento nel campo “IaC tool” è necessario inserire il file “.zip” corrispondente nella sezione “Upload File”, di seguito vengono indicate le specifiche per ogni tipologia:

| **Tipologia script** | **Contenuto obbligatorio del file .zip** |
|----|----|
| Ansible              | Instance.yaml - Vars.yaml                |
| Bicep                | Main.bicep - Main.parameters.json        |
| Kubernetes           | Solo files di tipo .YAML                 |
| Terraform            | Main.tf - Variable.tf - Provider.tf      |

Oltre ai files descritti nella tabella è possibile aggiungere nello zip un file di tipo “.png / .jpg / .img” che verrà poi utilizzato come immagine della Card corrispondente

![Selezione della tipologia](assets/images/extract/media/image217.png)

Una volta inseriti tutti i dati, in basso a destra sono disponibili “Save draft”, che salva la versione come bozza, e “Save and publish”, che la pubblica rendendola utilizzabile in fase di provisioning; dopo il salvataggio l’utente viene reindirizzato nella lista dei servizi disponibili

###### Servizi “azure pipeline”

Viene data la possibilità all’ utente di definire dei servizi “Azure Pipeline” Questa tipologia di servizio permette alla Movincloud di invocare l’esecuzione di una pipeline remota DEVOPS utilizzabile tramite la funzionalità di provisioning

Nella configurazione dei servizi “Azure Pipeline” possiamo individuare una sezione generale composta dai parametri:

- “Categories”: inserire un testo libero nel campo e selezionare dalla dropdown una categoria già configurata oppure è possibile aggiungere una nuova categoria cliccando il pulsante “+” nella dropdown.
- “Name”: il nome del servizio che sarà visualizzato nella card corrispondente.
- “Description”: la descrizione del servizio che verrà mostrata nella card relativa.

![Parametri generali "Azure pipeline service"](assets/images/extract/media/image218.png)

Anche per questo servizio sarà possibile, tramite il campo “upload File” , inserire un file di tipo “.zip” che contenga nello zip un file di tipo “.png / .jpg / .img” che verrà poi utilizzato come immagine della Card corrispondente.

Successivamente sarà necessario compilare i parametri specifici del servizio, in particolare bisognerà inserire:

- “Organizzazione” : il nome dell’ organizzazione DevOps dove risiede la pipeline.
- “Project”: il nome del progetto DevOps dove risiede la pipeline.
- “PAT”: il personal access token privato generato dal portale “Azure DevOps”.

Una volta compilati questi campi è possibile cliccare il pulsante “Test” per verificare i parametri inseriti.

Se i dati inseriti non sono validi verranno visualizzati diversi messaggi di errore che indicano quale parametro è errato (ad esempio: “Specified Organization is not valid.”) e il pulsante diventa rosso con scritto “FAIL”, quando tutti i parametri sono corretti il pulsante diventa di colore Verde con scritto “OK”.

![Parametri specifici delle Pipeline](assets/images/extract/media/image219.png)

Dopo aver effettuato il test correttamente sarà possibile selezionare la pipeline da eseguire utilizzando il campo “Select Pipeline” e cliccando su una opzione disponibile .

!!! info "Nota"
    Le immagini che seguono non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

![Selezione della pipeline](assets/images/extract/media/image220.png)

Una volta inseriti tutti i dati, in basso a destra sono disponibili “Save draft”, che salva la versione come bozza, e “Save and publish”, che la pubblica rendendola utilizzabile in fase di provisioning; dopo il salvataggio l’utente viene reindirizzato nella lista dei servizi disponibili

###### Servizi “HELM”

Possiamo configurare all’ interno della Movincloud anche dei servizi di tipo “HELM”, selezionando la tipologia “IaC service” e, nel campo “IaC tool”, lo strumento “Helm”. Con il campo “Chart source” si sceglie da dove arriva la chart: “Helm repository or OCI reference”, indicandone il repository nei campi che seguono, oppure “Uploaded file (.tgz o .zip)”, caricando la chart insieme al servizio; in questo secondo caso il file deve contenere Chart.yaml, al primo livello o dentro un’unica cartella, e non superare i 10 MB.

Per la configurazione di questi servizi è necessario inserire questi parametri:

- “Categories”: inserire un testo libero nel campo e selezionare dalla dropdown una categoria già configurata oppure è possibile aggiungere una nuova categoria cliccando il pulsante “+” nella dropdown.
- “Chart name”: il nome effettivo del HELM CHART che verrà utilizzato.
- “Chart repository”: l’URL relativo alla repository contenente l’ HELM CHART da utilizzare.
- “Repository username”: se il repository indicata sopra è privata sarà necessario indicare un username per effettuare l’accesso al repository.
- “Repository password”: se il repository indicata sopra è privata sarà necessario indicare la password per l’utenza indicata in alto.
- “Chart version”: indica quale versione della chart utilizzare.
- “Cluster”: indicare quale è il cluster dove installare l'applicativo.
- “Description”: la descrizione del servizio che verrà mostrata nella card relativa.
- “Image”: in questa sezione è possibile inserire un file di tipo .png che verrà utilizzato come immagine del servizio su interfaccia.
- “Immutable”: selezionando questo flag, durante il provisioning non sarà possibile modificare le impostazioni del servizio.
- “Namespace”: inserire il nome per il namespace dove effettuare il deploy
- “Name”: il nome del servizio che sarà visualizzato nella card corrispondente.
- “Configuration (values.yaml)”: in questa sezione è possibile caricare il file values.yaml che verrà utilizzato per il provisioning.
- “Values schema”: facoltativo, è lo schema JSON dei values; inserendolo, in fase di ordine i parametri del servizio vengono proposti come form guidato invece che come editor di testo

![Parametri generali dei "HELM Services"](assets/images/extract/media/image221.png)

Per questi servizi viene data inoltre la possibilità di impedire qualunque tipo di modifica del servizio, selezionando quindi la voce "immutable" e inserendo un namespace ed un cluster nel quale effettuare i deploy degli applicativi

![Parametro "immutabile"](assets/images/extract/media/20250605003.png)

Una volta inseriti tutti i dati, in basso a destra sono disponibili “Save draft”, che salva la versione come bozza, e “Save and publish”, che la pubblica rendendola utilizzabile in fase di provisioning; dopo il salvataggio l’utente viene reindirizzato nella lista dei servizi disponibili

###### Servizi “GitOps (Argo CD)”

Con la tipologia “GitOps (Argo CD)” il servizio non viene caricato nel catalogo come pacchetto, ma viene descritto indicando dove si trovano i manifest da applicare: Argo CD si occupa poi di mantenere il cluster allineato al contenuto del repository.

I parametri da inserire sono:

- “Nome servizio” e “Descrizione”: il nome e la descrizione che verranno visualizzati nella card del servizio.
- “Repository Git”: l’indirizzo del repository che contiene la definizione da applicare.
- “Percorso nel repository”: la cartella, all’interno del repository, da cui leggere i manifest.
- “Branch, tag o commit”: il riferimento da seguire, per impostazione predefinita “main”.
- “Formato”: indica come è scritta la definizione, a scelta tra HELM, KUSTOMIZE e DIRECTORY.
- “Parametri Helm predefiniti (JSON)”: facoltativo, permette di indicare i valori da passare al chart.

![Parametri del servizio GitOps (Argo CD)](assets/images/extract/media/CA01.png)

Nella sezione “Accesso al repository Git” si indica con quali credenziali leggere il repository: è possibile scegliere “Repository pubblico senza credenziali” oppure una connessione già configurata per il tenant. Con il pulsante “Nuova connessione o rinnovo token” si inseriscono nome della connessione, username Git e PAT, mentre “Verifica accesso Git” controlla che le credenziali funzionino.

![Accesso al repository Git](assets/images/extract/media/CA02.png)

!!! info "Dove viene salvato il token"

    Il token non viene salvato tra i parametri del servizio ma in Argo, e ogni servizio può utilizzare una connessione diversa. Le connessioni vengono gestite per singolo tenant: se nel portale sono selezionati più tenant è necessario selezionarne uno solo prima di crearle o rinnovarle.

###### “Managed Service”

I “Managed Service” sono i servizi gestiti dalla piattaforma: non vengono descritti con un form di parametri ma con un unico file YAML di definizione, che viene scritto nell’editor presente in pagina.

![Editor della definizione di un Managed Service](assets/images/extract/media/CA03.png)

Nella sezione “Standard environment” si indicano le tipologie di provider ammesse e il sottosistema preferito: indicandolo, chi ordina il servizio lo trova già selezionato e salta il passo di scelta dell’ambiente.

Per non partire da una pagina vuota si possono usare il pulsante “Use an example”, che carica nell’editor una definizione di esempio, e il campo “Load a published version”, che ricarica una delle definizioni già pubblicate.

Il flusso è il seguente:

- Inserire il contenuto YAML della definizione nell’editor e cliccare “Validate and preview”: finché la definizione non supera i controlli il servizio non può essere salvato.
- Quando la verifica va a buon fine, nome, descrizione, categorie e immagine della card vengono ricavati dalla definizione stessa, così come la versione del servizio.
- Con “Save and publish” la definizione viene installata sul cluster. Durante la pubblicazione la bozza resta bloccata; se la pubblicazione non si completa è disponibile un pulsante per ritentarla.

![Pubblicazione di un Managed Service](assets/images/extract/media/CA04.png)

##### Versioni dei servizi

I servizi di catalogo sono versionati: ogni card riporta il numero di versione e lo stato della stessa, che può essere “Draft” (bozza non ancora disponibile), “Published” (pubblicata e utilizzabile per il provisioning) oppure “Deprecated” (non più proponibile per nuovi deploy).

![Versione e stato nella card di un servizio](assets/images/extract/media/CA05.png)

Nella pagina del servizio i pulsanti disponibili dipendono dallo stato della versione aperta.

- “Save draft”: salva le modifiche senza rendere disponibile la versione.
- “Save and publish”: pubblica la versione, rendendola utilizzabile in fase di provisioning.
- “Create draft from this version”: crea una nuova bozza a partire dalla versione corrente.
- “Deprecate version”: rende la versione non più disponibile per nuovi deploy, mentre le istanze già create conservano la propria versione.

![Gestione delle versioni di un servizio](assets/images/extract/media/CA06.png)

!!! info "Le versioni pubblicate non si modificano"

    Una versione pubblicata è immutabile: per cambiare la configurazione di un servizio è necessario creare una nuova versione a partire da quella esistente.

##### Modifica ed Eliminazione Services

Oltre alla creazione di un Service, è possibile effettuarne la modifica e l’eliminazione utilizzando i due pulsanti presenti in basso a destra in ogni card

![Operazioni disponibili per i Services](assets/images/extract/media/image222.png)

- Per modificare le informazioni di un “Service”, cliccare sul pulsante a forma di matita all’interno della card. Dopodiché, all’interno del form, l’utente può modificare i dati necessari e salvare con i pulsanti in basso a destra. Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina “Service” .

![Pagina di edit per un servizio](assets/images/extract/media/image223.png)

- Per eliminare un “Service”, cliccare sul pulsante a forma di cestino all’interno della card. Fatto ciò, appare una modale che chiede se eliminare soltanto la versione selezionata (“Delete this version”) oppure tutto il servizio con tutte le sue versioni (“Delete the whole service”).

![ Eliminazione di un servizio](assets/images/extract/media/image224.png)

#### Gestione Blueprints

Per accedere alla funzionalità delle “Blueprint”, nel menu laterale cliccare su “Catalog” e poi sulla voce “Blueprints”.

![Accesso alle "Blueprint"](assets/images/extract/media/CA07.png)

Nella pagina delle blueprint viene visualizzata la lista delle blueprint configurate nel sistema .

![Pagina delle Blueprint](assets/images/extract/media/image225.png)

##### Aggiunta nuova blueprint

Dalla pagina “Blueprint”, è possibile per l’utente poter creare una nuova blueprint, accedendo nell’apposita sezione come mostrato in figura, cliccando l’“hamburger menu” presente in alto a destra e selezionando come opzione “Add Blueprint”.

![Aggiunta nuova Blueprint](assets/images/extract/media/image226.png)

L’utente viene reindirizzato nello step 1 della creazione di una “Blueprint” dove è possibile inserire tutte le informazioni generali della blueprint. Dopo aver inserito i dati cliccare il pulsante “Save blueprint” per salvare la bozza della blueprint, per i dettagli sullo status è possibile consultare il paragrafo successivo.

In questo passo sono presenti anche i parametri che definiscono su quali sistemi la blueprint può essere utilizzata:

- “Supported provider types”: le tipologie di provider ammesse; lasciando il campo vuoto la blueprint è utilizzabile su qualunque tipologia.
- “Subsystem”: il sottosistema da utilizzare, che se ancora disponibile viene selezionato automaticamente durante il provisioning.

![Blueprint step 1](assets/images/extract/media/image227.png)

Viene aperta una modale di conferma inserimento, una volta cliccato “yes” per continuare l’utente visualizzerà lo stato 2 della creazione di una blueprint.

Cliccando “No” verrà annullato l’inserimento della bozza.

![Blueprint conferma della bozza](assets/images/extract/media/image228.png)

Nello step 2 della creazione di una Blueprint è necessario cliccare all’ interno del campo “Upload File” e utilizzando la finestra di upload windows selezionare il file “.CSAR” che contiene la Blueprint .

Dopo aver selezionato un file cliccare sul pulsante “Upload” in basso a destra per lanciare il processo di validazione del file, seguendo la lista di stati presente nel paragrafo

![Inserimento file](assets/images/extract/media/image229.png)

##### Status delle Blueprint

Essendo le “Blueprint” degli oggetti complessi, che devono essere opportunamente configurati, è stato inserito un sistema di validazione dei files inviati per permettere l’utilizzo dei soli servizi “Blueprint” configurati correttamente.

Nello specifico esistono 4 possibili “STATUS”, riportati come etichette colorate nella card di ogni blueprint:

1. Ready to use (verde): indica che la blueprint è configurata correttamente e sarà possibile utilizzarla durante il “Provisioning”.
2. Validating (giallo): indica che la Movincloud sta validando il contenuto della Blueprint; finché la validazione è in corso la lista si aggiorna automaticamente ogni 30 secondi.
3. Has error (rosso): indica che il file inviato non è valido e dovrà essere reinserito dall'utente dopo averlo corretto.
4. Draft (grigio): indica che la “blueprint” è stata creata come bozza ma non contiene all’ interno il file CSAR necessario, una volta inserito il file la blueprint passerà allo status Validating.

![Status delle Blueprint](assets/images/extract/media/image230.png)

##### Visualizzazione, Modifica ed Eliminazione delle Blueprint

In ogni card sono presenti il pulsante della funzionalità principale e, nella freccia accanto, un menu con le altre funzionalità disponibili:

la funzionalità “Show”: permette di visualizzare i dettagli della blueprint, una volta cliccato l’utente verrà reindirizzato nella pagina di visualizzazione della blueprint .

- Properties: in questa sezione è possibile consultare le informazioni base della blueprint.
- Provisioning plan: in questa sezione è presente il grafico bpmn che ci fornisce una rappresentazione grafica degli “step” previsti dalla “Blueprint”.
- Topology: La topologia di una blueprint è la disposizione dei componenti in un cluster Kubernetes. In questa sezione possiamo visualizzare graficamente la struttura del sistema tra i diversi pod, servizi e componenti.

!!! info "Blueprint in bozza"

    Per le blueprint in stato “Draft” la funzionalità principale è “Finish configuration”, che riporta sul passo di caricamento del file CSAR, e la voce “Edit” non viene proposta.

![Sezioni della pagina Blueprint "view"](assets/images/extract/media/image231.png)

La funzionalità “Edit” permette di visualizzare e modificare tutti i parametri della blueprint, compreso il file CSAR relativo , contiene le seguenti sezioni:

- Properties: in questa sezione è possibile modificare le informazioni base della blueprint
- Provisioning plan: in questa sezione è presente il grafico bpmn che ci fornisce una rappresentazione grafica degli “step” previsti dalla “Blueprint”. In questa sezione sono presenti tre pulsanti per modificare il plan, il primo a forma di “cartella” permette l’upload sulla pagina di edit di un nuovo file BPMN , il secondo “download” permette di scaricare l’attuale file bpmn visualizzato , il terzo sulla destra “Upload” effettua la sovrascrittura dell’attuale file bpmn disponibile per la blueprint.
- Topology: La topologia di una blueprint è la disposizione dei componenti in un cluster Kubernetes. In questa sezione possiamo visualizzare graficamente la struttura del sistema tra i diversi pod, servizi e componenti .
- Update Model: in questa sezione, disponibile soltanto in modifica, è possibile eseguire l’upload del file CSAR; effettuando questa modifica la Blueprint tornerà nello stato “Validating” per validarne il contenuto.

![Sezioni della pagina Blueprint "edit"](assets/images/extract/media/image232.png)

![Sezione Plan di una Blueprint](assets/images/extract/media/image233.png)

![Sezione Topology di una Blueprint](assets/images/extract/media/image234.png)

![Sezione Model di una Blueprint](assets/images/extract/media/image235.png)

La funzionalità “Delete”: permette di eliminare definitivamente la blueprint dal sistema. Per farlo basta confermare l’eliminazione cliccando il tasto “Yes” visualizzato nella modale di conferma eliminazione.

![Eliminazione di una Blueprint](assets/images/extract/media/image236.png)

### Strumenti di reportistica

La funzionalità di reportistica, specifica per funzionalità, permette di generare dei report globali delle informazioni disponibili per i vari
provider, all’ interno delle pagine verrà data anche la possibilità di creare dei file per facilitare la condivisione delle informazioni.

Per accedere alla funzionalità, nel menu laterale sotto “Catalog”, cliccare sulla voce “Reports”

![Accesso al report di Catalogo](assets/images/extract/media/image141.png)

#### Tipologie di report disponibili

**Missing SKU** – Elenco degli SKU di provider non presenti nel listino del catalogo Movincloud, se presente. Di conseguenza, il prezzo cliente per gli SKU mancanti sarà dato dall'applicazione della percentuale di sconto/ricarico configurata nella sezione Administration

#### Creazione di un report

In alto sulla destra della pagina possiamo cliccare sul pulsante “New Report” per avviare la creazione di un report, nello specifico viene visualizzata una modale che contiene la lista delle tipologie di report disponibili.

![Creazione nuovo report](assets/images/extract/media/image142.png)

Una volta selezionata la tipologia di report cliccare sul pulsante “Configure” per selezionare i provider da includere nel report, nella finestra appena aperta troviamo il campo “Date Range” con l’intervallo di date dei dati da includere, il campo “Provider” che permette di selezionare uno o più provider preesistenti nel sistema, successivamente è possibile selezionare uno o più sottosistemi da includere nel report, se non vengono selezionati dei provider non sarà possibile selezione nessun sottosistema. Infine è presente una sezione “tag” per includere le sole risorse che presentano il tag inserito

![Configurazione del report](assets/images/extract/media/image143.png)

A questo punto l'utente può scegliere tra due diverse azioni:

- Creare un report statico che verrà salvato nel sistema.
- Programmare una schedula che generi il report periodicamente.

Per confermare la creazione di un report statico verificare che per il campo “Report type” sia stato selezionato “One-Shot” e cliccare il pulsante “Submit” presente in basso.

Dopo un periodo di caricamento sarà possibile visualizzare nella lista il report appena generato .

![Lista dei report effettuati](assets/images/extract/media/image144.png)

##### Schedulazione del report

Se invece si vuole programmare l’esecuzione dei report automatica sarà necessario selezionare “Recurring” per il campo “Report Type”, in questo caso la finestra si aggiorna per mostrare i parametri aggiuntivi per la configurazione del report periodico .

I parametri da inserire, raccolti nelle sezioni “Delivery Options” e “Scheduling Options”, sono:

- “Schedule Dates Mode”: indica come viene calcolato l’intervallo di dati di ogni esecuzione, scegliendo tra “Time Period” (un periodo predefinito), “Last N days” (gli ultimi N giorni) e “Fixed Dates” (date fisse).
- “Data Period”: il periodo dei dati da includere nel report, coerente con la modalità scelta.
- Period: permette di comporre la frequenza di invio del report (oraria, giornaliera, settimanale, ...) utilizzando l’apposito editor; gli orari indicati sono in UTC e sotto l’editor viene mostrata l’espressione cron corrispondente.
- "First schedule now": se selezionato la prima esecuzione viene lanciata subito.
- "First Schedule Date" e "First Schedule Time": data e ora della prima esecuzione pianificata.
- "Do not set end schedule date": se selezionato la schedulazione non ha una scadenza; in caso contrario vanno indicate data e ora di fine.
- "Receive only if not empty": se selezionato il file non verrà inviato quando all' interno non sono presenti informazioni.
- “Report's language”: permette di selezionare la lingua utilizzata nel report.
- File format: permette di selezionare una o più tipologie di file da includere nella mail.
- User E-mails: permette di inserire una mail alla quale inviare i report, dopo aver inserito una mail è necessario premere “Invio” sulla tastiera per confermarne l’inserimento, una volta premuto la mail appena inserita passerà nel box in fondo e il campo verrà svuotato per permettere l’inserimento, se necessario, di una nuova mail.

![Parametri dei report schedulati](assets/images/extract/media/image145.png)

Avendo configurato tutti i parametri il pulsante “Submit” diventerà cliccabile, cliccarlo per confermare l’inserimento e dopo un periodo di caricamento sarà possibile visualizzare nella lista il report appena generato .

![Lista dei report effettuati](assets/images/extract/media/image144.png)

##### Lista dei report schedulati

Per visualizzare la lista dei report schedulati, selezionare il tab “Scheduled” presente in alto sulla sinistra nella pagina dei report
.

![Lista dei report schedulati](assets/images/extract/media/image146.png)

In questa pagina troviamo la lista e le relative informazioni dei report schedulati presenti nel sistema, per ogni risultato è possibile, cliccando il pulsante “Tre punti” sulla destra, effettuare quattro operazioni:

- Visualizzare l’ ultimo report generato .
- Editare le impostazioni della schedula, non sarà possibile modificare i provider o sottosistemi selezionati.
- Eliminare la schedula per interrompere l’invio delle e-mail.
- Sospendere o riattivare la schedula (“Disable schedule” / “Enable schedule”) senza eliminarla.

![Modifica di una schedule](assets/images/extract/media/image147.png)

##### Utilizzo dei report

Cliccando sulla riga di un report statico, o utilizzando il pulsante “Show report” disponibile per i report schedulati sarà possibile visualizzare la pagina di dettaglio del report selezionato .

Sotto il titolo del report sono riportati i filtri usati per generarlo e l’intervallo di date dei dati.

Più in basso è presente la tabella riassuntiva dei risultati; se il report contiene dei dati, a destra compaiono i pulsanti “PRINT” ed “EXPORT”.

Cliccando sul pulsante “PRINT”, appare una modale di anteprima della stampa. Per stampare il report, cliccare sul pulsante in basso a destra “Stampa”, a questo punto si avvierà la stampa del suddetto.

Cliccando sul pulsante “EXPORT”, è possibile esportare il report in formato “.csv”, “. json” o “.pdf”.

Per tornare alla lista dei report, in basso a destra, cliccare sul pulsante “CLOSE” oppure in alto a sinistra cliccare sulla freccia che punta verso la sinistra, accanto al titolo del report.

![Dettagli dei report](assets/images/extract/media/image148.png)
