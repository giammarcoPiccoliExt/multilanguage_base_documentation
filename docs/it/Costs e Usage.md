# Cost and Usages

La Movincloud raccoglie, attraverso le API messe a disposizione dai provider, i dettagli dei costi degli asset di inventario.

Nella eventualità che i provider non espongano dati riguardo i costi, questi potranno essere inseriti editorialmente nel catalogo in modo che possano essere poi conteggiati all’interno di questa funzionalità.

I costi vengono raccolti con la suddivisione per costo giornaliero e per risorsa. Successivamente, come avviene per la parte delle metriche, i dati vengono normalizzati e aggregati per permettere una visualizzazione uniforme della dashboard.

!!! danger "Attenzione"
    Come indicato anche sulle dashboard dei costi i dati relativi alle ultime 48 ore non sono ancora stati confermati dai relativi provider, possiamo prendere come riferimento questa tabella, ma per i dettagli è necessario verificare sulla documentazione del provider specifico.

Ad esempio:

| **Cloud Provider** | **Strumento/Metodo** | **Tempistiche di aggiornamento** | **Note** |
|----|----|----|----|
| Azure | Cost using export file | 6/7 giorni | nei primi 6 giorni del mese successivo vengono consolidati i costi del mese precedente |
| Azure | Cost Management | 8-24 ore | Dati consolidati aggiornati entro 24/48 ore; ritardo maggiore rispetto ad altri. |
| Google Cloud | Billing Dashboard | Alcune ore, massimo 24 ore | Aggiornamenti quasi in tempo reale; consolidamento fino a 24 ore. |
| Google Cloud | BigQuery Export | Ogni ora | Ritardo minimo per analisi avanzate tramite BigQuery. |
| Oracle Cloud | Cost Analysis | 4-6 ore, massimo 24 ore | alcuni servizi possono avere ritardi maggiori. |
| AWS | Cost Explorer | 8-24 ore | Dati aggregati aggiornati entro 12-24 ore. |
| AWS | Cost and Usage Reports (CUR) | 8-24 ore | Report dettagliati con ritardo simile. |
| AWS | CloudWatch Metrics (Billing) | Ogni 6 ore | monitoring quasi in tempo reale. |
| AWS | Budget Alerts | 3-5 ore | Notifiche rapide al superamento delle soglie di budget. |

La sezione Costs si apre dal menu laterale, come mostrato in figura, ed è organizzata nelle seguenti voci:

- **Dashboard** – la dashboard generale dei costi.
- **Dashboard Customer** – la dashboard con i soli costi ricalcolati della Movincloud.
- Le dashboard per tipologia di risorsa: **Virtual Machines**, **Data Stores**, **Clusters**, il gruppo **Networking** e il gruppo **Security**.
- **Usages** – la dashboard dei consumi.
- **Cost Management** – centri di costo e budget.
- **Reports** – la reportistica dei costi.

![Accesso a Costs](assets/images/extract/media/image238.png)

### Dashboard dei costi

La dashboard generale mostra l’andamento della spesa sul periodo selezionato: il totale dei costi, il ricarico applicato e la ripartizione per provider, con, più in basso, i grafici di aggregazione delle risorse, ad esempio per regione o per tipologia di servizio. Come mostrato in figura:

![Dashboard dei costi](assets/images/extract/media/image239.png)

Le dashboard dei costi e dei consumi sono dashboard Grafana integrate nella piattaforma: i grafici, i loro titoli e il loro ordine sono quelli configurati sulla dashboard e possono essere personalizzati, come descritto in “Personalizzazione dashboard dei costi e Usage”.

Per analizzare una singola tipologia di risorsa si usano le voci di menu dedicate (Virtual Machines, Data Stores, Clusters, Networking, Security), che aprono la stessa dashboard filtrata su quella tipologia. Come mostrato in figura:

![Filtrare per tipologia di risorsa](assets/images/extract/media/image240.png)

#### Filtri della sezione Costi

All’interno della pagina sono disponibili una serie di filtri che possono essere selezionati anche contemporaneamente per filtrare i risultati della dashboard.

Il filtro principale è il periodo di visualizzazione, lo possiamo trovare in alto a destra, cliccandoci verrà aperta una finestra di scelta dove sarà possibile sia inserire un intervallo di tempo personalizzato, utilizzando i campi “From” e “To” presenti sulla sinistra, o selezionare un intervallo di tempo predefinito dalla lista.

![Filtro temporale dei costi](assets/images/extract/media/image241.png)

In alto a sinistra della pagina è possibile filtrare le risorse recuperate per:

- **Tags**
- **Provider**
- **CMP Account**

Ogni filtro permette di selezionare dei valori multipli e i filtri possono essere combinati tra loro per raggiungere la granularità desiderata. Come mostrato in figura:

![Filtri della funzionalità costi](assets/images/extract/media/image242.png)

#### Panoramica dei dati mostrati

I grafici della dashboard sono raggruppati nelle sezioni descritte di seguito.

##### Sezione “General”

In questa sezione vengono mostrati all’utente dei grafici riassuntivi rappresentanti i costi di provider e della Movincloud sulla base dei filtri applicati.

Nel dettaglio:

- **Provider Total Cost:** grafico contenente la somma totale dei costi originali dei provider.  

- **Customer Cost Difference:** grafico contenente la differenza di costo tra la somma dei costi Movincloud addebitati al cliente e la somma dei costi originali dei provider.  
  *Serve a monitorare i margini di guadagno e la competitività dei prezzi offerti al cliente.*

- **Customer Cost Trend:** grafico contenente il totale dei costi Movincloud addebitati al cliente, con rispettiva percentuale di guadagno/perdita.  
  *Permette di osservare l’andamento economico nel tempo e rilevare picchi o anomalie nei costi.*

- **Provider Spend:** grafico contenente la somma dei costi originali per ciascun provider.  
  *Consente di identificare su quali provider si concentra la spesa e il livello di dipendenza.*

- **Effective Spend:** grafico contenente la somma dei costi Movincloud addebitati al cliente per ciascun provider.  
  *Aiuta a valutare la redditività ottenuta su ogni provider.*

![General](assets/images/extract/media/image243.png)

##### **Sezione “Organizational Entities”**

In questa sezione vengono mostrati all’utente dei grafici focalizzati sui costi generati da ciascuna entità organizzativa e da ciascun progetto.

Le entità organizzative sono i raggruppamenti che l’amministratore del tenant definisce in Movincloud per aggregare la spesa come preferisce, anche trasversalmente a più CSP: l’aggregazione si ferma al livello dei sottosistemi e non entra nel loro dettaglio interno.

Nel dettaglio:

- **Org Entity Provider Cost %:** Percentuale del costo totale dei provider, per ogni entità organizzativa.  
  *Permette di vedere come la spesa verso i provider si distribuisce sull’organizzazione.*

- **Org Entity Client Cost %:** Percentuale del costo totale addebitato al cliente, per ogni entità organizzativa.  
  *Mostra quali entità organizzative generano più fatturato.*

- **Org Project Provider Cost %:** Percentuale del costo totale dei provider, per ogni progetto.  
  *Utile per capire quali progetti pesano di più sulla spesa verso i provider.*

- **Org Project Client Cost %:** Percentuale del costo totale addebitato al cliente, per ogni progetto.  
  *Consente di confrontare i progetti dal punto di vista del fatturato generato.*

!!! info "Nota"
    Le immagini di questa sezione non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

##### **Sezione “Account and services”**

I due grafici mostrano la ripartizione percentuale della spesa tra gli account subordinati dei provider (**Sub Account Cost %**) e tra i servizi cloud (**Service Cost %**); la legenda riporta per ogni voce il costo in valuta. Servono a identificare gli account e i servizi che pesano di più sulla spesa. Come mostrato in figura:

![Account and services](assets/images/extract/media/image244.png)

##### **Sezione “SKUs”**

In questa sezione viene mostrata all’utente la tabella **Sku Costs**, con i costi generati da ciascuno SKU.

Per ogni SKU sono riportati la categoria di servizio (Service Category), il modello di prezzo (Price Model), il nome dello SKU (Sku Name), il costo del provider (Provider Cost).

*Consente l’analisi dettagliata dei costi a livello di unità di fatturazione e di evidenziare eventuali squilibri nei margini.*

![Skus](assets/images/extract/media/image246.png)

##### **Sezione “Resources”**

In questa sezione viene mostrata all’utente la tabella **Resource Effective Cost %**, con i costi generati da ciascuna risorsa.

Per ogni risorsa sono riportati il nome (Resource Name), il costo del provider (Provider Cost).

*Permette l’individuazione di risorse particolarmente costose o sottoutilizzate e fornisce visibilità sulla redditività delle singole risorse.*

![Resources](assets/images/extract/media/image247.png)

##### **Sezione “Types and regions”**

I tre grafici mostrano la ripartizione percentuale della spesa per tipologia di risorsa d’inventario (**Resource Type Cost %**), per regione (**Regional Cost %**) e per dipartimento di fatturazione (**Department Cost %**); la legenda riporta per ogni voce il costo in valuta.

I dipartimenti sono le aree tecniche con cui il CSP suddivide la spesa di una sottoscrizione o tenancy (ad esempio fatturazione, computing, insights, analytics), quindi l’elenco è vincolato a quanto restituisce il provider. È una vista più granulare di quella per entità organizzativa, perché scende dentro il sottosistema del CSP. Come mostrato in figura:

![Types and regions](assets/images/extract/media/image248.png)

##### **Sezione “History”**

I tre grafici mostrano l’andamento storico della spesa: il costo giornaliero di ogni account di fatturazione (**Historical Billing Accounts Costs**), il costo cumulato sul periodo (**Accumulated Billing Account History**) e la spesa totale di ogni sottosistema integrato nella Movincloud (**System Cloud Spend**). Nei primi due grafici le serie tratteggiate (Forecast) sono le previsioni, quelle continue i costi reali. Come mostrato in figura:

![History](assets/images/extract/media/image250.png)

### Dashboard Customer

La voce di menu **Dashboard Customer** apre una dashboard dedicata, con i soli costi ricalcolati della Movincloud: i costi effettivi ricevuti dai provider non sono visibili perché superflui per il cliente finale.

Rispetto alla dashboard generale è più sintetica ed è organizzata nelle sezioni **General**, **Organizational Entities**, **Account and services**, **SKU**, **Resources**, **Types and regions** e **History**; il periodo proposto di default è il mese corrente.

La stessa visualizzazione viene proposta agli utenti configurati con il parametro “LIMITED”, che quindi anche dalla voce Dashboard vedono i soli costi ricalcolati.

![Accesso alla dashboard dei costi limitata](assets/images/extract/media/image251.png)

### Dashboard dello “Usage”

Oltre alle dashboard dei costi, nel modulo Costs della Movincloud l’utente potrà visualizzare un’ulteriore dashboard, focalizzata sui consumi delle risorse d’inventario integrate nella piattaforma.

Navigando dunque alla voce **Usages** del menu, verranno mostrate informazioni generiche e di dettaglio sul consumo dei singoli servizi/sku integrati e sulle rispettive risorse. Come mostrato in figura:

![Accesso a "Usages"](assets/images/extract/media/image252.png)

#### Filtri della sezione Usage

Il periodo di visualizzazione si sceglie in alto a destra, come per la sezione Costi. In alto a sinistra sono invece disponibili più filtri rispetto alla dashboard dei costi: oltre a **Tags**, **Provider** e **CMP Account** sono presenti **Resource Type**, **Cloud Service** e **Usage Sku**. Questi ultimi due determinano il servizio cloud e lo SKU su cui sono costruiti i grafici della pagina.

![Filtri della funzionalità costi](assets/images/extract/media/image249.png)

#### Panoramica dei dati mostrati

##### Pannello “Sku Resource Daily Average”

Il primo grafico è focalizzato sullo SKU selezionato come filtro dall’utente e mostra la media giornaliera consumata da ogni risorsa correlata allo specifico SKU.

Si tratta di un grafico riassuntivo, che indica all’utente quali risorse, per un determinato SKU, sono mediamente più utilizzate e di conseguenza quali tra esse potrebbero generare maggiore costo.

![Sezione "SKU resource"](assets/images/extract/media/image253.png)

##### Pannello “Skus Daily Average Usage”

Il secondo grafico rappresenta la media giornaliera consumata da ogni SKU del servizio cloud selezionato.
È un grafico riassuntivo che mostra all’utente l’andamento generale del consumo.

Per ogni SKU, infatti, viene indicata la media di consumo e l’unità di misura, nel range temporale specificato, per fornire sommariamente quali di essi sono mediamente più utilizzati e di conseguenza quali di essi potrebbero generare maggiore costo per l’utente.

![Sezione "Skus Usage"](assets/images/extract/media/CT01.png)

##### Pannello “Skus Usage”

Una terza tabella riporta, per ogni SKU del servizio cloud selezionato, il modello di prezzo (Price Model), la categoria di servizio (Service Category), il nome dello SKU, il consumo totale del periodo (Usage) e la relativa unità di misura (Unit of Measure). Come mostrato in figura:

![Pannelli di riepilogo della Usage](assets/images/extract/media/CT02.png)

##### Pannello “Historical Sku Usage”

Il primo grafico temporale mostra l’andamento giornaliero del consumo dello specifico SKU, selezionato come filtro nella dashboard.

Nel caso in figura, si evidenzia un consumo (in ore) costante nel tempo, utile all’utente per fasi successive d’analisi.

![Sezione "Historical SKU"](assets/images/extract/media/CT03.png)

##### Pannello “Sku Resources Usage”

Il secondo grafico temporale mostra invece l’andamento giornaliero del consumo dello specifico sku, per ogni risorsa correlata ad esso.

Questo grafico, dunque mostra all’utente il dettaglio storico del grafico precedente, evidenziando quali risorse sono coinvolte nel consumo dello specifico sku e in che misura lo sono.

Quest’ultimo grafico è particolarmente utile all’utente perché evidenzia quali risorse vengono effettivamente utilizzate nell’ambito di uno sku specifico e, di conseguenza, quali tra esse potrebbero portare maggiori costi all’utente o essere pagate senza nemmeno essere utilizzate. Come mostrato in figura:

![Pannelli temporali della Usage](assets/images/extract/media/image254.png)

### Personalizzazione dashboard dei costi e Usage

Per la personalizzazione delle dashboard è possibile consultare la [guida ufficiale](https://grafana.com/docs/grafana/latest/)

### Cost Management

La voce **Cost Management** permette di suddividere la spesa del tenant in centri di costo e di associare a ciascuno di essi un budget con le relative soglie di avviso.

La sezione è divisa in tre tab: **Overview**, **Cost Center** e **Budgets**.

Il tab **Overview** è una dashboard che riepiloga la situazione di un budget e di un centro di costo, selezionabili in alto nella pagina, ed è organizzata nelle sezioni *Budget Overview*, *Cost Center Overview*, *Cloud Details* e *Resources Details*.

![Dashboard Cost Management](assets/images/extract/media/CT04.png)

#### Centri di costo

Un centro di costo raggruppa le risorse di cui si vuole seguire la spesa separatamente, ad esempio un reparto, un progetto o un cliente.

Dalla lista dei centri di costo, il menu “Tre punti” sulla destra permette di aprirne il dettaglio (“Show”), di modificarlo (“Edit”) o di eliminarlo (“Delete”); per attivarlo o disattivarlo si usa invece l’interruttore nella colonna “Active”.

![Menu centro di costo](assets/images/extract/media/CT05.png)

Il dettaglio in sola lettura è organizzato nei tab **Overview**, **Assignments** e **Budgets**. Dal menu “Tre punti” in basso nella finestra di dettaglio si apre l’analisi della spesa con “Show Analytics”.

Per crearne uno, dal tab “Cost Center” avviare la creazione con il pulsante “Create Cost Center” e seguire il wizard in tre passi:

1. **Basic Info** – nome e descrizione del centro di costo.
2. **Assignments** – le regole con cui le risorse vengono assegnate al centro di costo: per tag, per tipologia di risorsa, per singola risorsa o per sottosistema. I criteri possono essere combinati tra loro.
3. **Review** – il riepilogo di quanto inserito, da confermare per creare il centro di costo.

![Creazione centro di costo](assets/images/extract/media/CT06.png)

#### Budget

Un budget fissa l’importo di spesa previsto per un periodo e avvisa quando la spesa si avvicina a quella soglia o la supera.

![Budget](assets/images/extract/media/CT07.png)

La creazione si avvia dal tab “Budgets” con il pulsante “Create Budget” e segue un wizard in quattro passi: **Basic Info**, **Select scope**, **Alerts** e **Review**.

![Creazione Budget](assets/images/extract/media/CT08.png)

Nel primo passo si indicano:

- Il **nome** e la **descrizione** del budget.
- La **validità** (Budget Validity): mensile (Monthly), trimestrale (Quarterly) o annuale (Yearly), e la **data di inizio**.
- La **valuta** e l’**importo** previsto.
- L’opzione **“Allocate to cost center/tenant”**: se attivata, nel passo successivo si sceglie se assegnare il budget a un centro di costo o all’intero tenant; se non lo è, il budget non viene allocato.

Nel passo **Alerts** si definiscono gli avvisi: una o più soglie, espresse come importo o come percentuale del budget, e gli indirizzi e-mail a cui inviare la notifica.

!!! note "Nota"
    Oltre alle soglie configurate, una notifica viene sempre inviata al raggiungimento del 100% del budget.

Il dettaglio di un budget è organizzato in due tab: **Overview**, con importo, validità e date di inizio e fine, e **Alerts**, dove si vedono la barra di consumo del budget e lo storico degli avvisi inviati, con data e ora (Timestamp), soglia superata (Threshold), spesa rilevata (Spent) e sforamento (Overshoot). Dal menu “Tre punti” in basso nella finestra di dettaglio, la voce “Force thresholds evaluation” esegue subito la verifica delle soglie, senza attendere il controllo periodico. Si apre l’analisi della spesa con “Show Analytics”.

![Dettaglio Budget](assets/images/extract/media/CT09.png)

### Strumenti di reportistica

La funzionalità di reportistica, specifica per funzionalità, permette di generare dei report globali delle informazioni disponibili per i vari
provider, all’ interno delle pagine verrà data anche la possibilità di creare dei file per facilitare la condivisione delle informazioni.

Per accedere alla funzionalità selezionare la voce **Reports** del menu. Come mostrato in figura:

![Accesso al report dei costi](assets/images/extract/media/image141.png)

#### Tipologie di report disponibili

Le tipologie di report vengono proposte dalla piattaforma al momento della creazione e possono variare in base alla configurazione. Quelle previste per i costi sono:

- **Costs Summary** – Sommario dei costi, in base alla combinazione di filtri selezionata.
- **Costs Summary - Group By Resource** – Sommario dei costi raggruppati per tipologia di risorsa.
- **Costs Details** – Dettaglio dei costi nel tempo, in base alla combinazione di filtri selezionata.
- **Costs Details - Group By Resource** – Dettaglio dei costi nel tempo, raggruppati per tipologia di risorsa.
- **Cost Center Summary** – Sommario dei costi per centro di costo.
- **Budget Overview** – Panoramica dei budget con il dettaglio dei consumi.
- **Budget - Consumption Detail** – Dettaglio del consumo di budget per risorsa e SKU.
- **FinOps Report** – Report FinOps.

#### Creazione di un report

In alto sulla destra della pagina possiamo cliccare sul pulsante “New Report” per avviare la creazione di un report, nello specifico viene visualizzata una modale che contiene la lista delle tipologie di report disponibili. Come mostrato in figura:

![Creazione nuovo report](assets/images/extract/media/image142.png)

Una volta selezionata la tipologia di report cliccare sul pulsante “Configure” per indicare il contenuto del report. Nella finestra appena aperta, nella sezione “Report Data”, è possibile selezionare:

- Il **periodo di riferimento** (Date Range), inserendo data di inizio e di fine.
- Uno o più **provider** tra quelli presenti nel sistema; finché non viene selezionato almeno un provider la lista dei sottosistemi resta vuota.
- Uno o più **sottosistemi** (Subsystem) da includere nel report.
- I **tag**, per includere le sole risorse che presentano il tag inserito.

!!! note "Nota"
    Alcune tipologie di report, ad esempio “Budget Overview”, non prevedono parametri: dopo “Configure” la piattaforma chiede semplicemente conferma per generare subito il report.

Come mostrato in figura:

![Configurazione del report](assets/images/extract/media/image143.png)

A questo punto l'utente può scegliere tra due diverse azioni:

- Creare un report statico che verrà salvato nel sistema.
- Programmare una schedula che generi il report periodicamente.

Per confermare la creazione di un report statico verificare che per il campo “Report type” sia stato selezionato “One-Shot” e cliccare il pulsante “Submit” presente in basso.

Dopo un periodo di caricamento sarà possibile visualizzare nella lista il report appena generato. Come mostrato in figura:

![Lista dei report effettuati](assets/images/extract/media/image144.png)

##### Schedulazione del report

Se invece si vuole programmare l’esecuzione dei report automatica sarà necessario selezionare “Recurring” per il campo “Report Type”, in questo caso la finestra si aggiorna per mostrare i parametri aggiuntivi per la configurazione del report periodico.

Nella sezione “Report Data” il periodo non si indica più con una singola coppia di date, ma scegliendo una delle tre modalità del campo **Schedule Dates Mode**:

- **Time Period**: un periodo relativo all’esecuzione del report, scelto dall’elenco “Data Period”.
- **Last N days**: il numero di giorni da considerare a ritroso rispetto all’esecuzione del report.
- **Fixed Dates**: date di inizio e di fine fisse.

Nella sezione “Delivery Options” si indicano:

- **Report’s language**: la lingua utilizzata nel report.
- **File format**: una o più tipologie di file da includere nella mail.
- **User E-mails**: le mail a cui inviare i report; dopo aver inserito una mail è necessario premere “Invio” sulla tastiera per confermarne l’inserimento, una volta premuto la mail appena inserita passerà nel box in fondo e il campo verrà svuotato per permettere l’inserimento, se necessario, di una nuova mail.

Nella sezione “Schedule Options” si indicano:

- **Period**: la frequenza di invio del report (Hourly, Daily, Weekly, Monthly, Yearly). Scegliendo **Advanced** compare invece il campo “Cron Expression”, in cui scrivere direttamente l’espressione cron. Gli orari indicati sono in UTC.
- **First schedule now**: se selezionata, il primo report viene generato e inviato subito; deselezionandola compaiono i campi “First Schedule Date” e “First Schedule Time”, cioè il momento a partire dal quale la schedula diventa attiva.
- **Do not set end schedule date**: se selezionata la schedula non ha scadenza; deselezionandola compaiono i campi “End Schedule Date” e “End Schedule Time”.
- **Receive only if not empty**: se selezionato il file non verrà inviato quando al suo interno non sono presenti informazioni. Come mostrato in figura:

![Parametri dei report schedulati](assets/images/extract/media/image145.png)

Avendo configurato tutti i parametri il pulsante “Submit” diventerà cliccabile, cliccarlo per confermare l’inserimento e dopo un periodo di caricamento sarà possibile visualizzare nella lista il report appena generato.

![Lista dei report effettuati](assets/images/extract/media/image144.png)

##### Lista dei report schedulati

Per visualizzare la lista dei report schedulati, selezionare il tab “Scheduled” presente in alto sulla sinistra nella pagina dei report. Come mostrato in figura:

![Lista dei report schedulati](assets/images/extract/media/image146.png)

In questa pagina troviamo la lista e le relative informazioni dei report schedulati presenti nel sistema, per ogni risultato è possibile, cliccando il pulsante “Tre punti” sulla destra, effettuare quattro operazioni:

- Visualizzare l’ultimo report generato.
- Editare le impostazioni della schedula, non sarà possibile modificare i provider o sottosistemi selezionati.
- Attivare o disattivare la schedulazione, per sospendere temporaneamente l’invio senza perdere la configurazione.
- Eliminare la schedula per interrompere l’invio delle e-mail. Come mostrato in figura:

![Modifica di una schedule](assets/images/extract/media/image147.png)

##### Utilizzo dei report

Cliccando sulla riga di un report statico, o utilizzando il pulsante “Show report” disponibile per i report schedulati sarà possibile visualizzare la pagina di dettaglio del report selezionato.

All’interno della pagina sono presenti, in alto, il totale dei costi provider (“TOTAL COSTS”), il totale dei costi Movincloud (“TOTAL CMP COSTS”) e il periodo di riferimento del report e, sotto di essi, la tabella riassuntiva dei dati. A destra sono presenti due pulsanti: “PRINT” ed “EXPORT”.

Cliccando sul pulsante “PRINT”, appare una modale di anteprima della stampa. Per stampare il report, cliccare sul pulsante in basso a destra “Stampa”, a questo punto si avvierà la stampa del suddetto.

Cliccando sul pulsante “EXPORT”, è possibile esportare il report in formato “.csv”, “. json” o “.pdf”.

Per tornare al tab “Ready”, in basso a destra, cliccare sul pulsante “CLOSE” oppure in alto a sinistra cliccare sulla freccia che punta verso la sinistra, accanto al titolo del report.

![Dettagli dei report](assets/images/extract/media/image148.png)
