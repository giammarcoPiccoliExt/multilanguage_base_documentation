# Administration

La funzionalità di Administration è la base di partenza per poter utilizzare la Movincloud.

I provider inseriti all’interno di questa funzionalità verranno utilizzati dal sistema per recuperare tutte le informazioni necessarie.

All’interno della funzionalità sarà possibile:

- Configurare i cloud provider che potranno essere utilizzati nel Tenant di riferimento.
- Configurare i gruppi di sottosistemi dei vari provider.
- Configurare i cloud SIEM dei vari provider.
- Configurare i KeyVault dei vari provider.
- Configurare i sistemi di backup per il Backup e il Disaster & Recovery dei vari provider.
- Configurare i Confidential Computing per i vari provider.
- Inserire più sottosistemi contemporaneamente a partire da un file.
- Organizzare i sottosistemi in progetti.
- Gestire il listino dei servizi erogati.

### provider/sottosistemi

#### Lista dei sottosistemi

Per accedere alla funzionalità di Administration, cliccare sull’icona del menu in alto a sinistra e selezionare la voce “Administration”

![Accesso alla funzionalità di Administration](assets/images/extract/media/image42.png)

A questo punto, l’utente si ritrova all’interno della pagina “Cloud Systems”, dove possiamo visualizzare delle informazioni generali sui sottosistemi, ad esempio il provider di riferimento e la data di creazione del sottosistema, con una spunta se il sistema è di tipo On-Premise e un indicatore di stato che segnala se il sottosistema sta rispondendo correttamente.

Il selettore “Show” in alto a destra commuta la lista tra i “Systems” e i “Subsystem groups”, cioè i contenitori di sottosistemi. Cliccando in corrispondenza della "freccia" sulla riga di un gruppo possiamo visualizzare i sottosistemi al suo interno e le loro informazioni

![Lista dei sottosistemi](assets/images/extract/media/270125001.png)

Inoltre, per ogni sottosistema è disponibile uno state, rappresentato da un “led” colorato:

- Verde: il funziona correttamente nella Movincloud “state: ok”.
- Rosso: il sottosistema non è più utilizzabile dalla Movincloud “state : failed”.

La Movincloud effettua periodicamente dei test di connessione su tutti i  sottosistemi configurati, quando un sottosistema fallisce questo controllo, lo status del sottosistema viene aggiornato e vengono disabilitati tutti i processi di recupero delle informazioni (costi, inventario, monitoring, sicurezza).

Questo potrebbe accadere, ad esempio quando il secret o le password utilizzate per connettersi scadono e devono essere rinnovate.
Andando a modificare il sottosistema è possibile inserire i nuovi parametri di connessione per ristabilirne il corretto funzionamento, che verrà confermato dallo state "OK"

##### **Informazioni sui cron-job dei sottosistemi**

Ogni tenant effettua, durante la giornata, diverse operazioni di recupero delle informazioni disponibili per tutti i sottosistemi configurati, così da permettere all’utente di visualizzare tutti i dati necessari utilizzando la sola Movincloud.

Per visualizzare l'esito di queste operazioni, cliccare sulla riga del sottosistema e all' interno della modale selezionare il pulsante "Show discovery info"

Oltre alle quantità di operazioni e il loro esito , scorrendo in basso è possibile visualizzare la lista e i relativi dettagli cliccando la "freccia" in corrispondenza dell' operazione interessata.

![Informazioni sui cron-job ](assets/images/extract/media/image55.png)

##### Visualizzazione, modifica ed eliminazione di un sottosistema

Per visualizzare i dati di un Cloud Provider, all’interno della lista, cliccare sul menu “tre punti” in  corrispondenza del Cloud Provider di interesse e cliccare su “Show” .

![Accesso al Cloud Provider in modalità visualizzazione](assets/images/extract/media/image43.png)

In questa pagina è possibile visualizzare la configurazione del Provider

![Sottosistema in modalità visualizzazione](assets/images/extract/media/image44.png)

Se il provider è di tipo “ON-PREMISE” sotto la configurazione sarà visibile una tabella che riporta le capacità utilizzabili sul sistema e la lista delle risorse già presenti nel sottosistema

![Lista macchine On-Premise](assets/images/extract/media/image45.png)

Per tornare alla pagina dei Cloud Provider, in basso a sinistra, cliccare sul pulsante “Close”.

Per modificare i dati di un Cloud Provider, all’interno della lista, cliccare sul menu “tre punti” in corrispondenza di un Cloud Provider, e cliccare su “edit”

![Accesso al Cloud Provider in modalità edit](assets/images/extract/media/image46.png)

Fatto ciò, l’utente si ritroverà all’interno della pagina del Cloud Provider in modalità "edit", modalità che consente di modificare i dati.

Per tornare alla pagina dei Cloud Provider, in basso a sinistra, cliccare sul pulsante “Save”.
A questo punto, l’utente si ritroverà all’interno della pagina dei Cloud Provider.

![Avvio per l'eliminazione di un Cloud Provider](assets/images/extract/media/image47.png)

Per eliminare un Cloud Provider, all’interno della lista, cliccare sul menu “tre punti” in corrispondenza di un Cloud Provider, e cliccare su “Delete”

![Conferma eliminazione del Cloud Provider](assets/images/extract/media/image48.png)

Fatto ciò, apparirà una modale in cui è necessario cliccare sul pulsante “Remove”

A questo punto, il Cloud Provider non sarà più presente all’interno della lista e verrà lanciato il flusso di rimozione asset sul resource-manager.

##### **Modello di costo per i provider “On-Premise”**

Per gestire i costi dell’utilizzo delle risorse per i provider “On-Premise” viene data la possibilità di definire un modello di costo specifico per sottosistema.

Il modello di costo permette di configurare sia i costi “provider” cioè quelli realmente sostenuti e successivamente di applicare una percentuale di sconto o ricarico da applicare al cliente.

I provider che utilizzano questa funzionalità sono:

- VMWare
- VCloud Director
- RedHat Edge
- OpenShift
- Kubernetes
- Proxmox

Per poter modificare il modello cliccare il pulsante “tre punti” in corrispondenza di un sottosistema e selezionare la voce “Cost Model”. La voce è disponibile solo per i provider elencati sopra e solo sui sistemi che non appartengono a un gruppo di sottosistemi; per tutti gli altri, al suo posto, compare la voce “Refresh Costs” descritta nel paragrafo seguente.

![Accesso al cost model del sottosistema](assets/images/extract/media/image49.png)

Nella pagina del modello troviamo una prima sezione generica dove sarà possibile configurare i campi:

- Currency: la moneta di riferimento da utilizzare per il sottosistema.
- Discount/Surcharge: una percentuale di sconto o ricarico da applicare ai costi del cliente.

![Modello di costo](assets/images/extract/media/270125002.png)

Successivamente cliccando il pulsante “Add Rate” verrà aperta una modale nella quale, dopo aver scelto una metrica (specifica per il provider) e la relativa unità di misura da utilizzare, verrà inserito il prezzo da applicare a tutti gli elementi del sottosistema, infine cliccare il pulsante “Save” per confermare l’inserimento .

![Selezione della metrica da prezzare](assets/images/extract/media/image51.png)

Per confermare la modifica al modello dopo aver inserito tutte i costi per ogni tipologia di componente disponibile cliccare il pulsante “Apply” in basso.

Il modello di costo ha delle versioni: ogni versione vale dal giorno indicato nel campo “Valid from” fino all’inizio della successiva, così i costi di un giorno passato restano calcolati con i prezzi di quel giorno. La versione iniziale non ha data ed è valida da sempre. Il selettore “Price list version” in alto permette di spostarsi tra le versioni esistenti, il pulsante “New version” di crearne una a partire da una data, e “Delete version” di rimuoverla: i giorni che copriva torneranno a usare la versione precedente.

![Modello dei costi completo](assets/images/extract/media/image52.png)

!!! info "Metriche disponibili"

    L’elenco delle metriche proposte da “Add Rate” dipende dal tipo di provider e le relative descrizioni vengono mostrate nella lingua selezionata nel portale: cambiando lingua cambiano le descrizioni, non le metriche disponibili.

    Il modello è identificato dalla coppia provider/sottosistema più la versione: due sottosistemi dello stesso provider hanno modelli indipendenti.

##### **Aggiornamento manuale dei costi**

Viene data la possibilità all’ utente di effettuare un aggiornamento manuale dei costi in caso di necessità, questa operazione asincrona può essere richiesta singolarmente per sottosistema o globalmente su tutto il tenant, che viene propagato automaticamente su tutti i sottosistemi disponibili.

Per richiedere l’aggiornamento di un singolo sottosistema cliccare il pulsante “tre punti” sulla riga del sottosistema e selezionare la voce “Refresh Costs”

![Aggiornamento manuale dei costi](assets/images/extract/media/image53.png)

All’interno della modale si indica l’intervallo di date per il quale devono essere riscaricati e riconfermati i costi del sottosistema selezionato; l’intervallo proposto è l’ultimo mese. Le date di estrazione non sempre coincidono con quelle di fatturazione del provider, quindi l’intervallo va scelto con un margine. Dopo la conferma possiamo andare nella sezione “Info dei cron-job” per verificare le operazioni.

Inoltre è possibile richiedere l’aggiornamento dei costi per tutto il tenant: cliccando prima sul pulsante “hamburger menu” disponibile in alto a destra e selezionando la voce “Refresh Costs”, l’attività sarà distribuita su tutti i sottosistemi disponibili nella pagina

![Aggiornamento dei costi su tutto tenant](assets/images/extract/media/image54.png)

La modale è la stessa del refresh sul singolo sottosistema: si indica l’intervallo di date e si conferma.

![Configurazione del refresh costi](assets/images/extract/media/20250604001.png)

!!! info "Stato della richiesta e limiti"

    Ogni richiesta genera un’estrazione con un proprio stato: richiesta, in attesa di importazione, importazione in corso e infine completata, fallita o interrotta.

    Le importazioni contemporanee sono limitate (due nella configurazione predefinita): richiedendo l’aggiornamento su molti sottosistemi, le importazioni vengono eseguite in coda e non tutte insieme.

    Per i sottosistemi che utilizzano un modello di costo il menu propone la voce “Cost Model” al posto di “Refresh Costs”: i loro costi derivano dal modello e non vengono riscaricati dal provider.

##### **Configurazione dell’agent**

Per i sottosistemi gestiti tramite agent, nel menu “tre punti” della riga è disponibile la voce “Setup Agent”; la voce compare solo per i sottosistemi configurati in modalità agent e non inseriti in un gruppo di sottosistemi, quindi non è presente nella vista dei gruppi.

![Setup agent](assets/images/extract/media/AD01.png)

Alla prima apertura la pagina chiede di scegliere la versione dell’agent da installare, dalla quale viene generata la configurazione. Da qui è possibile scaricare la configurazione da applicare all’agent sulla macchina, applicarla al sottosistema oppure rimuoverla: prima di rimuoverla è necessario che l’agent sia già stato disinstallato dal sottosistema.

Nella sezione dei parametri si impostano l’intervallo di aggiornamento dell’inventario e l’intervallo di raccolta delle metriche, entrambi espressi in secondi. Lo storico riporta le installazioni e gli aggiornamenti già eseguiti, con la versione di partenza e quella applicata, mentre il monitoraggio mostra la versione in uso, lo stato, l’ultimo aggiornamento e l’ultimo contatto dell’agent.

![Configurazione del agent](assets/images/extract/media/AD02.png)

!!! info "Vincoli della configurazione"

    - La versione scelta deve essere tra quelle supportate per il tipo di sottosistema e i due intervalli devono essere valori maggiori di zero: con un intervallo nullo o negativo la configurazione viene rifiutata.
    - Il download del pacchetto è possibile solo dopo aver salvato la configurazione. Il pacchetto contiene le informazioni di connessione dell’agent, quindi va trattato come materiale riservato.
    - Per ogni sottosistema esiste una sola installazione attiva. Finché l’installazione esiste non è possibile togliere la modalità agent al sottosistema: va prima disinstallato l’agent e rimossa l’installazione.

##### Processo di recupero e calcolo dei costi

###### Struttura del recupero costi

Il processo di recupero dei costi viene effettuato dal modulo “Abstraction Layer”, questo modulo è composto da:

- Un sotto-modulo di ABS chiamato “layer” per ogni tipologia di provider (ad esempio “CMP-ABS-VMWare-layer”)
- ABS Gateway: è il sotto-modulo che si occupa di gestire la comunicazione e l’omologazione delle informazioni recuperate dai vari Layer dei diversi provider e le rende disponibili per gli altri moduli del sistema Movincloud.

Il processo di recupero dei costi viene effettuato da un cron-job, che viene lanciato una volta per provider, automaticamente durante le ore notturne.

Per i provider di tipo ON-Premise vengono generati automaticamente dalla Movincloud dei valori di usage basandosi sulla quantità risorse disponibili in inventario utilizzando gli stessi moduli “ABS”. Successivamente, come per gli altri provider, i valori di usage verranno utilizzati per calcolare i costi tramite il modello di costo descritto nella sezione Administration.

In caso di fallimento il processo viene schedulato automaticamente fino al raggiungimento di 3 tentativi. Nel caso in cui il sistema non dovesse riuscire a risolvere in maniera automatica è necessario l’intervento manuale. Inoltre, è possibile richiedere un aggiornamento dei costi manuale utilizzando i pulsanti disponibili nella sezione Administration.

In basso i dettagli specifici per tipologia di sottosistema

###### Recupero e calcolo costi cliente per il provider *Azure*

**Modalità di recupero:**

- **Modello "standard"**: Il modulo ABS richiede tramite le REST API messe a disposizione da Azure i costi per gli ultimi 2 giorni che vengono salvati all'interno del database Movincloud.
- **Modello "Storage Account"**: Il modulo ABS recupera un file che contiene le estrazioni dei costi effettuate suddivise per sottosistema, che vengono salvate all'interno del database Movincloud.
- **Modello "Billing storage"**: il modulo ABS recupera un file che contiene le estrazioni di tutte le sottoscrizioni disponibili nel "billing account", i risultati vengono divisi per sottosistema e salvati sul database

**Calcolo dei costi per singola risorsa:**

1. Il modulo ABS invia al modulo costi le informazioni di costo e le info sulla risorsa che li ha generati.
2. Il modulo costi verifica la configurazione del sottosistema per individuare la "tipologia di aggregazione", questo parametro indica quale catalogo utilizzare ([RISORSE](Catalog.md#risorse-e-relazioni-tra-risorse)
 o [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) così da calcolarne correttamente il prezzo
3. Il modulo costi verifica se l'identificativo della risorsa(UUID) è presente nel [catalogo Movincloud](Catalog.md#gestione-elementi-di-catalogo-Movincloud), se presente il sistema moltiplica lo usage per il costo di catalogo
4. Se la risorsa non è presente a catalogo (quindi non rientra nello step precedente) la Movincloud applicherà la percentuale di sconto/ricarico configurata [nel sottosistema](Administration.md#parametri-azure)

###### Recupero e calcolo costi cliente per il provider *AWS*

- **Modello "standard"**: Il modulo ABS interroga le API di AWS Cost Explorer per ottenere i costi degli ultimi 2 giorni, salvando i dati all'interno del database Movincloud.
- **Modello "ARN ROLE"**: Il modulo ABS assume un ruolo IAM specifico ([ARN ROLE](Administration.md#parametri-amazon-web-services)) per accedere ai dati di billing di AWS. I costi vengono estratti e suddivisi per sottosistema, quindi salvati nel database Movincloud.

**Calcolo dei costi per singola risorsa:**

1. Il modulo ABS invia al modulo costi le informazioni di costo e le info sulla risorsa che li ha generati.
2. Il modulo costi verifica la configurazione del sottosistema per individuare la "tipologia di aggregazione", questo parametro indica quale catalogo utilizzare ([RISORSE](Catalog.md#risorse-e-relazioni-tra-risorse)
 o [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) così da calcolarne correttamente il prezzo
3. Il modulo costi verifica se l'identificativo della risorsa(UUID) è presente nel [catalogo Movincloud](Catalog.md#gestione-elementi-di-catalogo-Movincloud), se presente il sistema moltiplica lo usage per il costo di catalogo.
4. Se la risorsa non è presente a catalogo (quindi non rientra nello step precedente) la Movincloud applicherà la percentuale di sconto/ricarico configurata [nel sottosistema](Administration.md#parametri-amazon-web-services)

###### Recupero e calcolo costi cliente per il provider *Google*

- **Modello "standard"**: Il modulo ABS interroga le API di Google Cloud Billing per ottenere i costi degli ultimi 2 giorni, salvando i dati all'interno del database Movincloud.
- **Modello "Dataset Export"**: Il modulo ABS accede ai dati di billing esportati da **BigQuery**. I costi vengono estratti, suddivisi per sottosistema e salvati nel database Movincloud.

**Calcolo dei costi per singola risorsa:**

1. Il modulo ABS invia al modulo costi le informazioni di costo e le info sulla risorsa che li ha generati.
2. Il modulo costi verifica la configurazione del sottosistema per individuare la "tipologia di aggregazione", questo parametro indica quale catalogo utilizzare ([RISORSE](Catalog.md#risorse-e-relazioni-tra-risorse)
 o [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) così da calcolarne correttamente il prezzo
3. Se il campo "Cost from USD currency" è stato selezionato il sistema utilizzerà per il calcolo il prezzo in USD (restituito dal provider), al quale viene applicata una percentuale di sconto/ricarico definita nella sezione administration, altrimenti viene utilizzato il prezzo già convertito in EUR.
4. Il modulo costi verifica se l'identificativo della risorsa (UUID) è presente nel [catalogo Movincloud](Catalog.md#gestione-elementi-di-catalogo-Movincloud), se presente il sistema moltiplica lo usage per il costo di catalogo.
5. Se la risorsa non è presente a catalogo (quindi non rientra nello step precedente) la Movincloud applicherà la percentuale di sconto/ricarico configurata [nel sottosistema](Administration.md#parametri-google-cloud)

###### Recupero e calcolo costi cliente per i provider *Oracle, OracleExAcc, OracleOCI*

- **Modello "standard"**: Il modulo ABS interroga le API ORACLE per ottenere i costi degli ultimi 2 giorni, salvando i dati all'interno del database Movincloud.

**Calcolo dei costi per singola risorsa:**

1. Il modulo ABS invia al modulo costi le informazioni di costo e le info sulla risorsa che li ha generati.
2. Il modulo costi verifica la configurazione del sottosistema per individuare la "tipologia di aggregazione", questo parametro indica quale catalogo utilizzare ([RISORSE](Catalog.md#risorse-e-relazioni-tra-risorse)
 o [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) così da calcolarne correttamente il prezzo
3. Il modulo costi verifica se l'identificativo della risorsa (UUID) è presente nel [catalogo Movincloud](Catalog.md#gestione-elementi-di-catalogo-Movincloud), se presente il sistema moltiplica lo usage per il costo di catalogo.
4. Se la risorsa non è presente a catalogo (quindi non rientra nello step precedente) la Movincloud applicherà la percentuale di sconto/ricarico configurata [nel sottosistema](Administration.md#parametri-oracle)

I tipi "OracleExAcc" e "OracleOCI" usano le stesse credenziali OCI del tipo "Oracle", ma non prevedono il parametro di aggregazione: per questi due tipi lo step 2 non si applica (vedi [Parametri OracleExAcc](#parametri-oracleexacc) e [Parametri OracleOCI](#parametri-oracleoci)).

###### Recupero e calcolo costi cliente per i provider *Kubernetes, OpenShift, VCloud Director, VMWare, RedHat Edge, Proxmox*

- *Modello "standard"*: Il modulo ABS genera dei dati di Usage su base di 24 ore per tutte le risorse disponibili nell'inventario, poiché i provider sono On-premise e le risorse sono tutte allocate al cliente.

**Calcolo dei costi per singola risorsa:**

1. Il modulo ABS invia al modulo costi le informazioni di costo e le info sulla risorsa che li ha generati.
2. la Movincloud applicherà la percentuale di sconto/ricarico configurata [nel modello di costo](Administration.md#modello-di-costo-per-i-provider-on-premise)

#### Creazione nuovo sottosistema

Per inserire un nuovo sottosistema all’ interno del portale bisogna cliccare sul “menu” disponibile in alto a destra e selezionare “Add Cloud Provider/Subsystem Group”

![Aggiunta di un nuovo Cloud Provider](assets/images/extract/media/image56.png)

L’utente visualizza i dati di base del sottosistema da inserire, spiegati in seguito.

##### **Parametri condivisi tra i provider**

All’ interno della pagina di creazione  possiamo notare 3 campi :

- Nome: indica il nome che verrà visualizzato per indicare il sottosistema.
- Tipo: indica la tipologia di cloud provider al quale appartiene il sottosistema.
- Versione: la versione relativa al provider del sottosistema da installare.

![Parametri generali di un sottosistema](assets/images/extract/media/image57.png)

Dopo aver selezionato la tipologia e la versione del sistema la maschera si aggiorna per visualizzare i parametri specifici in base al provider selezionato, visto che ognuno di loro gestisce l’autenticazione e le risorse in maniera differente.

Tutti i provider richiedono un’autenticazione, che può variare in base al sistema, per il recupero degli asset.

Queste informazioni sensibili, come password o certificati, vengono salvati in maniera sicura su un elemento infrastrutturale che si occupa della sicurezza dei dati <https://www.vaultproject.io/>.

!!! info "Come vengono conservate le credenziali"

    Le credenziali dei sottosistemi non sono salvate con la configurazione, ma in un documento dedicato del sistema di gestione dei segreti; la configurazione del sottosistema conserva soltanto il riferimento. Ogni credenziale è indicizzata dall’identificativo del sottosistema, così i segreti dei diversi sottosistemi e dei diversi tenant restano separati.

    Per i tenant per i quali è attiva la gestione con chiave propria (BYOK), le credenziali vengono cifrate con la chiave del tenant e conservate in un documento distinto. Due aspetti utili da conoscere:

    - l’attivazione della chiave propria riguarda le credenziali scritte da quel momento in poi: quelle già salvate restano dove si trovavano finché il sottosistema non viene modificato e salvato di nuovo;
    - la rimozione del tenant comporta la cancellazione della sua chiave e dei relativi segreti.

##### Verifica della connessione e salvataggio, condiviso tra i provider

Per tutti i sottosistemi sono disponibili in basso nella pagina 3 pulsanti

Il tasto “Close” che permette di annullare l’inserimento di un nuovo sottosistema.

Il tasto “Test Connection” serve ad effettuare un test di connessione utilizzando i parametri inseriti, in caso di errori il sistema ritorna un messaggio di errore che indica “Error: Unauthorized system” e il pulsante diventa di colore rosso, in caso contrario il pulsante diventerà verde e sarà possibile salvare il sottosistema utilizzando il tasto “Save”.

![Pulsanti di connessione](assets/images/extract/media/image58.png)

Al salvataggio, la Movincloud comunicherà al modulo che gestisce quella tipologia di provider, di caricare all’interno del nostro bus (Kafka) tutti gli item relativi all’inventario, metriche, costi ed elementi di security.

Lo stesso modulo, si occuperà successivamente di schedulare dei job per l’aggiornamento periodico di tutti gli asset presenti.

Dopo aver salvato, apparirà una modale che informa l’utente che non è possibile eliminare un cloud provider prima delle 24 ore. Dalla modale, cliccare su “OK”. Dopo aver fatto ciò, l’utente si ritrova all’interno della pagina dei Cloud Provider.

##### **Parametri Amazon Web Services**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema Amazon Web Services da inserire sono esposti nella tabella:

![Maschera di configurazione Amazon Web Services](assets/images/extract/media/image59.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| AccessKey \* | string | La chiave di accesso AWS è una stringa alfanumerica che identifica l'utente AWS. | ZYKZGVAKIS4YK5IXCAXB |
| SecretKey \* | password | La chiave di accesso segreta AWS è una stringa alfanumerica che viene utilizzata per autenticare l'utente AWS | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| use A role | Boolean | Specifica l’utilizzo di uno o più ruoli d’amministrazione per l’autenticazione su uno o più account specifico/i dell’organization del provider | true |
| Arn Role (solo se useArole è attivo) | string | Inserisci qui l'id Arn del ruolo associato ad un account specifico per l’esecuzione della fase di discovery di monitoring e per il provisioning | arn:aws:iam:{accountID}:role/{roleName} |
| Audit Arn Role (solo se useArole è attivo) | string | Inserisci qui l'id Arn di Audit del ruolo associato ad un account specifico per l’esecuzione della fase di discovery d’inventario | arn:aws:iam:{accountID}:role/{roleName} |
| Aggregator Name | string | Inserisci qui il nome dell’ aggregator sulle risorse per l’utilizzo del servizio AWS Config a supporto della fase di discovery d’inventario | aws-{aggregatorName} |
| Cost Bucket Path | string | Inserisci qui il path del bucket di storage delle query sui costi | s3://{bucketPath} |
| Cost Export Dataset ID | string | Inserisci qui l’ID del dataset dei costi sul quale eseguire le query | {databaseName}.{tableName} |
| usageAggregation | Boolean | Indica la tipologia di aggregazione utilizzata per il calcolo dei costi (true per le risorse, false per gli sku) | True |
| Rate Code Aggregation (solo se useAggregation è false) | Boolean | Indica se l’aggregazione degli sku avviene per sku ID o per rate code. | true |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione CMP | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

[Link a Compute Family](#compute-family)
[Link a Pool Confidential Services](#pool-confidential-services)

!!! info "Nota sul campo dayCost"

    Il valore indicato in `dayCost` deve essere maggiore di zero: se viene lasciato vuoto, oppure impostato a zero o a un valore negativo, il primo recupero considera gli ultimi 2 giorni. Il valore massimo accettato è 365 giorni.

!!! info "Configurazioni sul provider"
    1. Configurazione S3
        - Accedere ad **Amazon S3**.
        - Creare o utilizzare un bucket per i dati CUR.
        - Abilitare il **Bucket Versioning**.
    2. Definizione CUR
        - Accedere ad **Billing and cost management**
        - Andare nella sezione Data Exports
        - Configurare un nuovo report CUR come segue
            - Export details:
                - **Standard data export**: formato standard d'esportazione
                - **Export name**: nome del report
            - Data table content settings:
                - Selezionare **CUR 2.0**
                - Selezionare come granularità **Hourly**
            - Data export delivery options
                - file format: **Parquet**
                - file versioning: **Overwrite existing data export file**
            - Data export storage settings
                - Configurare il puntamento al bucket S3 con quello creato inizialmente
                - Configurare il prefisso del bucket path con **data**
    3. Creazione del ruolo IAM per Glue
        - Accedere ad **IAM**.
        - Creare un ruolo custom per la gestione di Amazon Glue.
        - Assegnare le seguenti policy:
            - `AWSGlueServiceRole` (policy standard AWS)
            - Policy custom per accesso al bucket S3:
    ```json
    {
    "Version": "2012-10-17",
    "Statement": [
        {
        "Effect": "Allow",
        "Action": [
            "s3:GetObject",
            "s3:PutObject"
        ],
        "Resource": [
                "arn:aws:s3:::{bucketPath}/*"
        ]
        }
    ]
    }
    ```
    4. Creazione database Glue
        - Accedere a **AWS Glue**.
        - Creare il database.
    5. Configurazione del Crawler
        - Creare un **crawler** in Glue:
            - Selezionare il ruolo custom precedentemente creato.
            - Definire il path S3 come `s3://{bucketPath}/data/`.
            - Impostare uno **scheduling** (es. ogni ora: `0 * * * * *`).
    6. Utilizzo in Athena
        - Dopo la prima esecuzione del crawler, i dati saranno disponibili in **Athena** per le query.
        - ⚠️ *Per dati storici passati, contattare il supporto AWS.*
    ---
    1. Configurazione e Aggregatori AWS
        1. Configurazione iniziale
            - Accedere ad **AWS Config** e fare clic su **Get started**.
            - Creare un bucket S3 per i dati aggregati.
            - Abilitare l'override per risorse di tipo **IAM** e lasciare le restanti opzioni di default; AWS creerà automaticamente il ruolo necessario.
        2. Aggregatore Config
            - Creare un **aggregatore di risorse** nell'apposita sezione **Aggregators**.
            - Includere tutte le regioni.
    ---
    1. Creazione utente IAM
        - Accedere ad **IAM** e andare nella sezione **Users**
        - Creare un nuovo utente o selezionarne uno preesistente.
        - Facoltativo: abilitare l'accesso a console per l'utente creato.

    2. Policy da assegnare all’utente
        - `AmazonAthenaFullAccess`
        - `AmazonS3FullAccess`
        - `AWS_ConfigRole`
        - `AWSConfigUserAccess`
        - `AmazonEC2ReadOnlyAccess`
        - `CloudWatchReadOnlyAccess`
        - Aggiungere la seguente policy custom per la gestione del bucket dei CUR
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "VisualEditor0",
          "Effect": "Allow",
          "Action": [ "s3:*" ],
          "Resource": [
            "arn:aws:s3:::{bucketPath}/",
            "arn:aws:s3:::{bucketPath}/*"
          ]
        }
      ]
    }
    ```
    3. Access Key
        - Generare **Secret Credential**.
        - Salvare la **Access Key** e **Secret Key** (non recuperabili in seguito).
        Per abilitare l’**assunzione di ruoli** tramite STS per servizi cross-account (es. AWS Config), associare la seguente policy all'utente creato:
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": "sts:AssumeRole",
          "Resource": [
            "arn:aws:iam::{accountIamID}:role/{roleName}"
          ]
        }
      ]
    }
    ```

##### **Parametri Azure**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici  del sottosistema Azure da inserire sono esposti nella tabella:

![Maschera di configurazione Azure](assets/images/extract/media/image60.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId **\*** | string | L'ID univoco del client che si connette al sottosistema Azure Cloud. Questo ID viene utilizzato per identificare il client e per autorizzare l'accesso alle risorse del sottosistema. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | La chiave segreta del client, utilizzata per autenticare il client con il sottosistema Azure Cloud. La chiave segreta deve essere tenuta segreta e non deve essere condivisa con nessuno. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | L'ID del tenant Azure a cui appartiene il sottosistema Azure Cloud. Il tenant è un'entità organizzativa in Azure che rappresenta un'azienda o un'organizzazione. | 884147733-ff13-4783-a765-834183773083 |
| subscriptionId \* | select | L'ID della sottoscrizione Azure utilizzata per accedere al sottosistema Azure Cloud, da scegliere tra quelle disponibili per il client indicato | 884147733-ff13-4783-a765-834183773083 |
| usageAggregation | boolean | Indica se l'aggregazione per "usage" è abilitata per la sottoscrizione. Quando questa spunta viene abilitata i costi del sottosistema verranno raggruppati per Tipologia risorsa | false |
| Storage account ID\*\* | String | Inserire il percorso dove vengono effettuate le esportazioni dei costi | /subscriptions/{{sottoscrizione}}/resourceGroups/{{resourcegroup}}/providers/Microsoft.Storage/storageAccounts/{{storage account}} |
| Cost from Billing storage\*\* | boolean | Selezionare questa casella per recuperare i costi in formato "billing Account" | true |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! warning "Variabili per il calcolo dei costi"

    Le variabili indicate con \*\* sono esclusive: ognuna attiva un sistema diverso per il calcolo dei costi, quindi se ne può utilizzare una sola. Attivando “Cost from Billing storage” il campo “Storage account ID” viene nascosto e svuotato, per cui non è possibile impostarli entrambi.
    Nello specifico possiamo:

    - Utilizzare il campo "Storage account ID" per recuperare i costi tramite le estrazioni automatiche effettuate singolarmente per sottosistema (solo se lo storage appartiene allo stesso tenant)
    - Utilizzare il campo "Cost from Billing storage" per recuperare i costi a livello di billing account, quindi utilizzando un solo file per tutte le sottoscrizioni disponibili (Sono necessari i permessi di Contributor e Blob Contributor )
    - Lasciando vuoti il campo "Storage account ID" e il campo "Cost from Billing storage" la Movincloud recupererà i costi utilizzando le API Azure predisposte per i costi giornalieri.

    Questa distinzione è necessaria per evitare che le API Azure rispondano con un errore 429 legato al grande numero di richieste effettuate, inoltre per utilizzare i metodi descritti precedentemente è necessario che il sistema Azure sia configurato correttamente e le utenze inserite abbiano tutti i permessi necessari

##### **Parametri AzureStack**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema AzureStack da inserire sono esposti nella tabella:

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId \* | string | L'ID univoco del client che si connette al sottosistema. Questo ID viene utilizzato per identificare il client e per autorizzare l'accesso alle risorse del sottosistema. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | La chiave segreta del client, utilizzata per autenticare il client con il sottosistema. La chiave segreta deve essere tenuta segreta e non deve essere condivisa con nessuno. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | L'ID del tenant Azure a cui appartiene il sottosistema | 884147733-ff13-4783-a765-834183773083 |
| url \* | string | L'url del manager di AzureStack | <https://portal.azurestack.local> |
| armEndpoint \* | string | L'indirizzo ARM al quale vengono inviate le richieste | <https://management.azurestack.local> |
| subscriptionId \* | select | L'ID della sottoscrizione utilizzata per accedere al sottosistema, da scegliere tra quelle disponibili per il client indicato | 884147733-ff13-4783-a765-834183773083 |
| costClientId \* | string | L'ID del client utilizzato per il recupero dei costi | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| costClientSecret \* | password | La chiave segreta del client utilizzato per il recupero dei costi | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| costTenantId \* | string | L'ID del tenant utilizzato per il recupero dei costi | 884147733-ff13-4783-a765-834183773083 |
| costSubscriptionId \* | select | L'ID della sottoscrizione dalla quale vengono recuperati i costi | 884147733-ff13-4783-a765-834183773083 |
| location \* | select | La regione del sottosistema, da scegliere tra quelle disponibili | Roma |
| totalCPU \* | int | Il numero totale di CPU virtuali del sottosistema | 128 |
| totalRAM \* | int | La RAM totale del sottosistema, in MB | 262144 |
| totalStorage \* | int | Lo spazio disco totale del sottosistema, in GB | 4096 |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

Per i provider on Premise, in particolare, vengono richiesti dati sulla capacità della infrastruttura, in modo tale che la Movincloud possa effettuare dei calcoli preliminari in molteplici scenari.

Per esempio, durante il provisioning, in modo tale da non superare la capacità massima consentita del provider.

##### **Parametri** **AzureStack HCI**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema AzureStack HCI da inserire sono esposti nella tabella:

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | L'username della macchina bridge | administrator |
| password \* | password | La password della macchina bridge | … |
| bridgeIp \* | string | L'indirizzo IP della macchina bridge | 10.0.0.15 |
| clientId \* | string | L'ID univoco del client che si connette al sottosistema. Questo ID viene utilizzato per identificare il client e per autorizzare l'accesso alle risorse del sottosistema. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | La chiave segreta del client, utilizzata per autenticare il client con il sottosistema. La chiave segreta deve essere tenuta segreta e non deve essere condivisa con nessuno. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | L'ID del tenant Azure a cui appartiene il sottosistema | 884147733-ff13-4783-a765-834183773083 |
| subscriptionId \* | select | L'ID della sottoscrizione utilizzata per accedere al sottosistema, da scegliere tra quelle disponibili per il client indicato | 884147733-ff13-4783-a765-834183773083 |
| location \* | select | La regione del sottosistema, da scegliere tra quelle disponibili | Roma |
| totalCPU \* | int | Il numero totale di CPU virtuali del sottosistema | 128 |
| totalRAM \* | int | La RAM totale del sottosistema, in MB | 262144 |
| totalStorage \* | int | Lo spazio disco totale del sottosistema, in GB | 4096 |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

Per i provider on Premise, in particolare, vengono richiesti dati sulla capacità della infrastruttura, in modo tale che la Movincloud possa effettuare dei calcoli preliminari in molteplici scenari.

Per esempio, durante il provisioning, in modo tale da non superare la capacità massima consentita del provider.

##### **Parametri AzureStack Hybrid Cloud**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema AzureStack Hybrid cloud da inserire sono esposti nella tabella:

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | L'username della macchina bridge | administrator |
| password \* | password | La password della macchina bridge | … |
| bridgeIp \* | string | L'indirizzo IP della macchina bridge | 10.0.0.15 |
| needBridge | boolean | Da attivare se la macchina bridge non si trova all'interno del cluster | false |
| clusterName | string | Il nome del cluster sul quale stabilire la sessione PowerShell, necessario se la macchina bridge non è nel cluster | cluster01 |
| ncUri | string | L'URI del controllore di rete | <https://nc.dominio.local> |
| totalCPU \* | int | Il numero totale di CPU virtuali del sottosistema | 128 |
| totalRAM \* | int | La RAM totale del sottosistema, in MB | 262144 |
| totalStorage \* | int | Lo spazio disco totale del sottosistema, in GB | 4096 |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

Per i provider on Premise, in particolare, vengono richiesti dati sulla capacità della infrastruttura, in modo tale che la Movincloud possa effettuare dei calcoli preliminari in molteplici scenari.

Per esempio, durante il provisioning, in modo tale da non superare la capacità massima consentita del provider.

##### Parametri dispositivi RedHat Edge

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema RedHat Edge da inserire sono esposti nella tabella.

![Maschera di configurazione Edge](assets/images/extract/media/image64.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId \* | string | L'id del client generato dal service account sul portale del provider | 104822473261100667392 |
| clientSecret \* | string | Secret del cliente utilizzato per la connessione | 82hg7ds1h0sds7392 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 10 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! info "Configurazione lato PROVIDER"

    Per poter inserire il sistema nella Movincloud sono necessarie alcune configurazioni da effettuare sul portale del provider.

    Nello specifico :

    - Creare un service account
        1. Accedi a https://console.redhat.com
        2. In alto a destra fai clic sull'icona ⚙ Settings → Service Accounts → Create service account.
        3. Inserisci Nome e Descrizione ➜ Create.
        4. Copia subito Client ID e Client Secret (il secret non verrà più mostrato) .
    
    - assegnare i permessi 
        1. Andare su Settings → User Access → Groups
        2. Creare un gruppo che contenga i seguenti permessi/ruoli:

    | Servizio| Ruolo consigliato|
    |---------------------|------------------|
    | Edge Management (fleet, update)     | **Edge Management Administrator** o **User**      |
    | Image Builder                       | **Image Builder Administrator** o **User**        |
    | Insights Inventory (lettura host)   | **Insights Inventory Viewer**                     |
    
    - Nella scheda Service accounts del gruppo ➜ Add service account ➜ seleziona l’account appena creato
    - Rotazione e revoca permessi
        1. Portale ➜ Service Accounts → menu (⋮)
        2. Seleziona **Reset credentials** per rigenera solo il Client Secret.
        3. Seleziona **Delete service account** per dismettere definitivamente l’automazione.

    Con questa configurazione puoi orchestrare in modo sicuro tutto il ciclo di vita edge – dalla generazione delle immagini al rollout degli aggiornamenti – senza mai usare credenziali personali.

##### Parametri Google Cloud

Funzionalità abilitate:

Recupero elementi di catalogo

- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema Google Cloud da inserire sono esposti nella tabella, il campo “Service account” può essere inserito sia automaticamente che manualmente come descritto nel paragrafo.

![Maschera di configurazione Google](assets/images/extract/media/image65.png)

Vengono indicati con \* i parametri obbligatori (disponibili in basso sotto la sezione relativa al service account).

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| serviceAccount \* | object | File di connessione generato dalla console Google | service_account.json |
| discoveryProjectId \* | select | Identificativo del progetto di cui si effettuerà il discovery, da scegliere tra quelli del service account | Theproject-547280 |
| costExportProjectId | string | Dataset id del service account di esportazione costi se il dataset è differente dal ProjectID | test-customer.test_customer.gcp_billing_export_resource_v1_01527DF_51B683_EB2A9 |
| usageAggregation | boolean | Indica se l'aggregazione per "usage" è abilitata per la sottoscrizione. Quando questa spunta viene abilitata i costi del sottosistema verranno raggruppati per Tipologia risorsa | false |
| Cost from USD currency | boolean | Indica se il costo finale è calcolato dal prezzo in USD o EUR | true |
| providerPriceDiscount \*\* (solo se costInUSD è true) | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi in USD del provider per tutte le risorse | 30 |
| catalogPriceDiscount \*\* | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | -5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

[Link a Compute Family](#compute-family)
[Link a Pool Confidential Services](#pool-confidential-services)
[Link a Services Description](#services-description)

!!! warning "Variabili per il calcolo dei costi"

    Le variabili indicate con \*\* Vengono utilizzate in maniera differente, per il calcolo del costo "cliente" a seconda della presenza del campo "Cost from USD currency".
    Nello specifico :

    - Se il campo è disattivato il valore inserito in "catalogPriceDiscount"v viene utilizzato come percentuale aggiunta al prezzo recuperato dal provider(o scontata se il valore è negativo) come per gli altri provider
    - Se il campo è attivato il valore inserito in "catalogPriceDiscount" e il valore di "providerPriceDiscount" viene utilizzato come coefficiente moltiplicato per il costo in USD recuperato dal provider

![Caricamento del file di configurazione](assets/images/extract/media/image66.png)

Effettuando l’upload del file il form viene completato automaticamente con i parametri necessari, ma è possibile anche inserirli manualmente (riquadro giallo presente nell’ immagine), seguendo la tabella, tutti i campi sono obbligatori:

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Type | string | Inserire il nome della tipologia di autenticazione configurata | service_account |
| project_id \* | string | Inserisci qui l'id univoco del progetto associato al service account | Theproject-367810 |
| private_key_id \* | string | Inserisci qui l'id univoco della chiave privata del service account | 55cb5cf903ee93ea1e9c294a07e46e0af0633e6 |
| private_key \* | password | Contiene la chiave privata del service account in formato PEM. È fondamentale per l'autenticazione del service account alle API di Google Cloud | -----BEGIN PRIVATE KEY-----MIIJQgIBADANB… |
| client_email \* | string | L'indirizzo e-mail univoco del service account. È utilizzato per identificare il service account quando si autentica alle API di Google Cloud | <user@dominio.com> |
| client_id \* | string | L'ID client del service account. È un identificatore univoco utilizzato per identificare il service account in Google Cloud | 104822473261100667392 |
| auth_uri \* | string | L'URI utilizzato per l'autenticazione del service account alle API di Google Cloud | <https://accounts.google.com/o/oauth2/auth> |
| token_uri \* | string | L'URI utilizzato per ottenere un token di accesso per il service account | <https://oauth2.googleapis.com/token> |
| auth_provider_x509_cert_url\* | string | L'URL del certificato X.509 utilizzato per l'autenticazione del service account | <https://www.googleapis.com/oauth2/v1/certs> |
| client_x509_cert_url \* | string | L'URL del certificato X.509 nel client | <https://www.googleapis.com/robot/v1/metadata/f543/myserviceaccount%40projectName.gserviceaccount.com> |

!!! info "Configurazione sul provider"

    1. Accesso a GCP Console
        - Vai su https://console.cloud.google.com/
        - Effettua il login con il tuo account Google Cloud.
    2. Creare o identificare il Service Account (SA)
    Dalla console, seleziona in alto il progetto nel quale voler aggiungere (o è già presente) il service account
    Dalla console, per creare il service account, vai su IAM and admin > Service accounts.
        Clicca su Create service account.
        Assegna id (es: my-service-account), nome e descrizione ed infine Create.
        Nella pagina dell'account di servizio, vai alla sezione Keys
        Clicca su Add key e seleziona Create new key
        Scegli il formato json e clicca su Create
        Scarica e conserva il file JSON in un luogo sicuro.
    3. Associare i permessi al Service Account

        Nella stessa pagina degli account di servizio, trova l'account appena creato e clicca sul suo nome.
        Vai alla sezione Permissions e nella tabella in basso, in corrispondenza del service account, nella colonna Inheritance clicca su Edit principal.
        Nel menù a comparsa, seleziona i ruoli appropriati per l'account di servizio. Di seguito l'elenco minimale dei ruoli per la Movincloud:
            - App Engine Admin
            - BigQuery Data Transfer Service Agent
            - Cloud OS Config Service Agent
            - Compute Admin
            - Kubernetes Engine Service Agent
            - OS Inventroy Viewer
            - Security Centre Service Agent
        Clicca su Save e aggiungi i permessi al service account.

    4. Abilitazione Service APIs

        Torna alla home della console
        Seleziona in alto il progetto nel quale è presente il service account
        Vai su APIs and services
        In alto cliccare su + Enable APIs and services
        Cerca nella barra di ricerca i servizi API da abilitare e clicca sul loro nome
        Una volta dentro il servizio API, seleziona Enable per abilitarlo; di seguito i servizi API per la Movincloud:
            - Cloud Monitoring API
            - Compute Engine API
            - Cloud Asset API
            - BigQuery API
            - Cloud Resource Manager API
            - OS Config API
            - Security Command Center API
            - Cloud Billing API
            - Service Usage API
            - Cloud Dataplex API

    5. Dataset dei costi

        Se il dataset dei costi è situato in un service account diverso da quello da voler integrare, specificare nella casello di testo Cost Export Dataset ID (mel modulo di creazione sottosistema presente in administration della Movincloud)la completa stringa di connessione al relativo dataset (es: projectId.datasetName.tableName)

##### Parametri Kubernetes

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema Kubernetes da inserire sono esposti nella tabella

![Maschera di configurazione Kubernetes](assets/images/extract/media/image67.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Certificate authority data \* | string | Inserire i dati relativi al certificato utilizzato dall’ utenza utilizzata per la connessione | Sgeijesf90434n7u3h97ef |
| Kubernetes API server URI \* | string | Inserire l’ URL del server al quale connettersi | <https://www.google.com/infos> |
| Authentication method \* | string | Il metodo di autenticazione da utilizzare: token oppure certificato. I campi richiesti nel seguito dipendono dalla scelta | token |
| User certificate Data \* | String | Solo per l’autenticazione a certificato. Inserire il certificato relativo all’ utenza utilizzata per la connessione | ---begin private key--- fnbsujffsfoije … |
| User key Data \* | String | Solo per l’autenticazione a certificato. Inserire la key relativa all’ utenza utilizzata per la connessione | Sf8j9jts4ewht7h3wfwj908w |
| User token \* | String | Solo per l’autenticazione a token. Token segreto relativo all’ utenza utilizzata per la connessione al provider | Sf8eufce9sfber4543jh8ddsfh89r43 |
| User name \* | String | Inserire l’username utilizzato per l’autenticazione | administrator |
| Label selector | string | Inserisci qui un selettore per filtrare le risorse recuperate dalla Movincloud, nel formato chiave=valore | Name=rossi |
| Discover all namespaces | boolean | Se attivo vengono recuperati tutti i namespace del cluster (richiede il permesso di elencarli); se spento vengono usati solo i namespace indicati | false |
| Namespaces Selector (utilizzato solo se "Discover all namespaces" è spento) | chips | Inserire qui la lista dei namespace dai quali recuperare le risorse | demo,infos,production |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! info "Configurazione sul provider"

    il metodo standard di autenticazione è tramite i parametri contenuti nel file kubeconfig.
    Il kubeconfig definisce:
        Endpoint API server (server)
        Metodo di autenticazione (certificati client, token, oidc, ecc.)
        Namespace di default
        Contesto
    Autenticazione:
        Tramite certificati client (client-certificate-data e client-key-data)

        Oppure tramite token (token nel contesto dell'utente)

    Esempio minimale di kubeconfig:

    apiVersion: v1
    kind: Config
    clusters:
    - cluster:
        certificate-authority-data: <ca-data>
        server: https://<api-server>
    name: my-cluster
    contexts:
    - context:
        cluster: my-cluster
        user: my-user
    name: my-context
    current-context: my-context
    users:
    - name: my-user
    user:
        token: <token>

##### **Parametri OpenShift**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema OpenShift da inserire sono esposti nella tabella:

![Maschera di configurazione OpenShift](assets/images/extract/media/image68.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Username **\*** | string | L'username dell' utenza OpenShift che verrà utilizzata per la connessione al provider | nome.cognome@mail.com |
| Password \* | password | La password del client, utilizzata per autenticare il client con il sottosistema. La chiave segreta deve essere tenuta segreta e non deve essere condivisa con nessuno. | np6KcXmbqfMGQLOEzfMt |
| API server port \* | integer | La porta sulla quale sono in ascolto le API OpenShift | 8090 |
| API url \* | string | L'url OpenShift sul quale effettuare le richieste | www.google.com |
| Label selector | string | Inserisci qui un selettore per filtrare le risorse recuperate dalla Movincloud, nel formato chiave=valore | Name=rossi |
| discover all Namespaces | boolean | Se l'utenza possiede permessi di amministratore su tutti i "progetti" di OpenShift verranno recuperati tutti i namespaces| false |
| Namespace selector (utilizzato solo se "discover all namespaces" è spento) | selection | Se l’utente utilizzato ha visibilità di un numero limitato di namespace è necessario inserire qui la lista dei namespaces abilitati | demo,infos,production |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! warning "Autorizzazioni utente"

    Se lasciamo attivo il campo "Discover all namespaces" selezionato è necessario che l'utenza abbia i permessi di amministrazione su **TUTTI** i namespaces, altrimenti non sarà possibile l'inserimento del sistema.

    Questa distinzione è necessaria perché il sistema OpenShift blocca automaticamente le richieste non autorizzate correttamente.

!!! info "Configurazione sul provider"

    Per connettere un sistema cluster OpenShift, è sufficiente disporre di un'utenza nominale o impersonale che abbia i privilegi adeguati (ad es. cluster-admin o comunque sufficienti per l'uso previsto) sul cluster.

    Autenticazione:

        Username e Password

    Note:

        In OpenShift è molto comune usare ServiceAccount appositamente create, con relative RoleBinding o ClusterRoleBinding.

        Le utenze possono essere sia umane (nominali) che tecniche (impersonali).

##### Parametri Proxmox

Funzionalità abilitate:

- Recupero elementi di inventario
- Recupero dei costi delle risorse

Il sottosistema Proxmox si collega indicando l’endpoint del server e le credenziali di accesso. Va indicata anche la capacità totale del sottosistema — CPU virtuali, RAM in GB e spazio disco in GB — perché Proxmox è un sistema on-premise e la capacità non può essere dedotta dal provider. Completano la maschera la porta dell’endpoint, la location e l’id dell’ordine di lavoro da associare al sottosistema.

L’unico campo sempre obbligatorio è la modalità agent. Quando la modalità agent non è attiva diventano però obbligatori tutti gli altri dati di collegamento: endpoint, utenza e password, Token ID e Token Secret e le tre capacità totali.

Tre spunte governano il comportamento del sottosistema:

- La modalità agent indica che il sottosistema viene gestito tramite agent; solo in questo caso, sul menu “tre punti” della riga, compare la voce “Setup Agent” descritta sopra.
- Una spunta indica di utilizzare le API di Proxmox VE.
- La modalità console nasconde all’utente gran parte dei dettagli infrastrutturali.

![Maschera di configurazione Proxmox](assets/images/extract/media/AD03.png)

##### **Parametri Oracle**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza

I parametri specifici del sottosistema Oracle da inserire sono esposti nella tabella:

![Maschera di configurazione Oracle](assets/images/extract/media/image69.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | Il nome utente utilizzato per l'autenticazione con OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | è un valore univoco che identifica il dispositivo, utilizzato per l'autenticazione con OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | L'ID del tenant OCI a cui ci si vuole connettere | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | La regione è la posizione geografica specifica in cui si trovano le risorse OCI. | eu-dcc-rome-1 |
| realm | string | Il nome del contenitore logico che raggruppa le risorse OCI e i relativi costi. | personal-realm.it |
| keyFile \* | password | un file PEM che contiene la chiave pubblica e privata utilizzata per l'autenticazione. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | -10 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! info "Ocid Tenant"

    Nella maschera l’“Ocid Tenant” (`tenantId`) non risulta marcato come obbligatorio, ma va comunque indicato: senza di esso la verifica della connessione non va a buon fine. Lo stesso vale per i tipi “OracleExAcc” e “OracleOCI”, che condividono la stessa maschera.

!!! info "Configurazione sul provider"

    Procedura per creare i parametri per integrazione esterna in Oracle Cloud Infrastructure (OCI):
    1. Accesso a OCI Console

        Vai su https://cloud.oracle.com/
        Effettua il login con il tuo account Oracle Cloud.

    2. Creare o identificare l’Utente IAM

        Nel menu principale della console, vai su Identity & Security > Users.
        Seleziona un utente esistente oppure crea un nuovo utente per l’integrazione:
            Clicca su Create User se devi crearne uno.
            Assegna un nome e un’email.
            Salva.

    3. Associare all’utente un gruppo con permessi adeguati

        Dopo aver creato l’utente, devi associarlo a un gruppo che ha i permessi per le risorse che vuoi gestire via API.
        Vai su Identity > Groups.
        Seleziona un gruppo (es. Administrators o crea un gruppo personalizzato).
        Clicca su Add User to Group e aggiungi l’utente appena creato.

    4. Generare la chiave API (Key File)

        Torna alla pagina utente (Identity > Users > seleziona l’utente).
        Vai nella scheda API Keys.
        Clicca su Add API Key.
        Hai due opzioni:
            Carica una chiave pubblica esistente (pubblica RSA).
            Oppure genera una nuova chiave pubblica e privata da console (scarica la chiave privata).
        Seleziona “Generate API Key Pair” per generare localmente la chiave:
            Scarica la chiave privata (.pem) e salvala con sicurezza (è il tuo Key File).
            La chiave pubblica sarà associata automaticamente all’utente.

    5. Ottenere i parametri richiesti

        Ocid Utente (User OCID):
            Vai su Identity > Users > seleziona utente.
            Trovi l’OCID utente nella pagina utente (formato ocid1.user.oc1..aaaaaaa...).
        Fingerprint:
            È il fingerprint della chiave pubblica API che hai aggiunto (visualizzato nella sezione API Keys).
        Ocid Tenant (Tenant OCID / Compartment OCID principale):
            Vai su Identity > Tenancy (clicca sul nome tenancy in alto a sinistra).
            Trovi l’OCID tenancy (è il tenant principale, es. ocid1.tenancy.oc1..aaaaaaa...).
        Regione:
            Scegli la regione del tuo OCI (es. eu-frankfurt-1, us-ashburn-1, etc).
            Lo trovi nella parte superiore destra della console o in Governance & Administration > Regions.
        Realm:
            Di solito è oc1 per la maggior parte dei tenant pubblici OCI. Puoi verificarlo nella documentazione o da CLI se necessario.

    Riassunto dei parametri e dove reperirli

    
    Parametro    Dove trovarlo / come ottenerlo
    Ocid Utente    Identity > Users > seleziona utente > OCID
    Fingerprint    Identity > Users > API Keys > fingerprint
    Ocid Tenant    Identity > Tenancy > OCID
    Regione    In alto a destra della console (es. eu-frankfurt-1)
    Realm    Generalmente oc1 (standard OCI realm)
    Key File    Chiave privata .pem generata al momento dell’API Key

##### Parametri OracleExAcc

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza

I parametri specifici del sottosistema OracleExAcc sono gli stessi del tipo “Oracle” e sono esposti nella tabella:

![Maschera di configurazione OracleExAcc](assets/images/extract/media/image70.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | Il nome utente utilizzato per l'autenticazione con OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | è un valore univoco che identifica il dispositivo, utilizzato per l'autenticazione con OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | L'ID del tenant OCI a cui ci si vuole connettere | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | La regione è la posizione geografica specifica in cui si trovano le risorse OCI. | eu-dcc-rome-1 |
| realm | string | Il nome del contenitore logico che raggruppa le risorse OCI e i relativi costi. | personal-realm.it |
| keyFile \* | password | un file PEM che contiene la chiave pubblica e privata utilizzata per l'autenticazione. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | -10 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

##### Parametri OracleOCI

I parametri del sottosistema OracleOCI sono gli stessi del tipo “Oracle”: la maschera è identica, compreso il parametro “realm” e i campi marcati come obbligatori.

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | Il nome utente utilizzato per l'autenticazione con OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | è un valore univoco che identifica il dispositivo, utilizzato per l'autenticazione con OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | L'ID del tenant OCI a cui ci si vuole connettere | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | La regione è la posizione geografica specifica in cui si trovano le risorse OCI. | eu-dcc-rome-1 |
| realm | string | Il nome del contenitore logico che raggruppa le risorse OCI e i relativi costi. | personal-realm.it |
| keyFile \* | password | un file PEM che contiene la chiave pubblica e privata utilizzata per l'autenticazione. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | number | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | -10 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | integer | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema (massimo 365, 2 come valore predefinito) | 15 |

##### **Parametri VCloud**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza

I parametri specifici del sottosistema VCloudDirector da inserire sono esposti nella tabella

![Maschera di configurazione VCloudDirector](assets/images/extract/media/image71.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| url \* | string | l'indirizzo del server VCloudDirector a cui ci si vuole connettere | <https://url.westeurope.com/tenant/org-zzg-435832> |
| tenantId \* | string | L'ID del tenant del VCloudDirector è l'identificatore univoco del tenant a cui ci si vuole connettere. | org-zzg-435832 |
| Use providerPermission | boolean | Da attivare se l'utenza ha tutte le autorizzazioni a livello provider , non attivandola non vengono recuperate tutte le informazioni ma delle sole organization abilitate | true |
| token \* | password | Il token di autenticazione per il VCloudDirector è una stringa segreta che viene utilizzata per autenticare l'utente con il VCloudDirector | aesZo6LextKTQx92VoRpyzaesZo6LextKT |
| Location | string | Inserire la posizione geografica del sistema | OnPremise |
| Total VCPU Capacity | int | Il numero totale di CPU virtuali del sottosistema | 128 |
| Total RAM Capacity (MB) | int | La RAM totale del sottosistema, in MB | 262144 |
| Total Storage Size Capacity (GB) | int | Lo spazio di storage totale del sottosistema, in GB | 4096 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

##### **Parametri VMWare**

Funzionalità abilitate:

- Recupero elementi di catalogo
- Recupero elementi di inventario
- Recupero delle metriche di utilizzo
- Recupero dei costi delle risorse
- Recupero delle informazioni di sicurezza
- Provisioning di risorse
- Provisioning di servizi
- Provisioning di blueprint complesse

I parametri specifici del sottosistema VMWare da inserire sono esposti nella tabella:

![Maschera di configurazione VMWare](assets/images/extract/media/image72.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| username \* | string | Il nome utente utilizzato per l’accesso al vCenter | administrator@vsphere.local |
| password \* | password | La password utilizzata per l’accesso al vCenter | … |
| url \* | string | L’url del vCenter a cui connettersi | <https://vcenter.dominio.local> |
| Location | string | La posizione del sottosistema on-premise, da scegliere tra quelle disponibili | Roma |
| Total VCPU Capacity \* | int | Il numero totale di CPU virtuali del sottosistema | 128 |
| Total RAM Capacity (MB) \* | int | La RAM totale del sottosistema, in MB | 262144 |
| Total Storage Size Capacity (GB) \* | int | Lo spazio di storage totale del sottosistema, in GB | 4096 |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| Tags | string | Le tag utilizzate per la multitenancy del sottosistema | ambiente=produzione |

!!! info "Tags e versione del vCenter"

    Il campo “Tags” è obbligatorio soltanto per i sottosistemi di versione 7.0.0, dove serve alla multitenancy; dalla versione 8.0.2 è facoltativo. Sul tenant di default il campo non viene proposto.

Per i provider on Premise, in particolare, vengono richiesti dati sulla capacità della infrastruttura, in modo tale che la Movincloud possa effettuare dei calcoli preliminari in molteplici scenari.

Per esempio, durante il provisioning, in modo tale da non superare la capacità massima consentita del provider.

#### Gruppi di sottosistemi

##### Gruppo di sottosistemi Azure

Per consentire alla Movincloud di sfruttare tutte le potenzialità offerte dal provider “Azure” è stata inserita la possibilità di configurare dei gruppi di sottosistemi

Durante la creazione di un provider selezionando la tipologia “Azure” possiamo notare la presenza di un campo esclusivo per il provider :

- Un box di conferma per indicare alla Movincloud se il provider in inserimento è un gruppo di sottosistemi.

![Opzione gruppo di sottosistemi Azure](assets/images/extract/media/image73.png)

I parametri specifici del sottosistema Azure da inserire sono esposti nella tabella seguente:

![Maschera di configurazione del gruppo di sottosistemi Azure](assets/images/extract/media/image74.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId **\*** | string | L'ID univoco del client che si connette al sottosistema Azure Cloud. Questo ID viene utilizzato per identificare il client e per autorizzare l'accesso alle risorse del sottosistema. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | La chiave segreta del client, utilizzata per autenticare il client con il sottosistema Azure Cloud. La chiave segreta deve essere tenuta segreta e non deve essere condivisa con nessuno. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | L'ID del tenant Azure a cui appartiene il sottosistema Azure Cloud. Il tenant è un'entità organizzativa in Azure che rappresenta un'azienda o un'organizzazione. | 884147733-ff13-4783-a765-834183773083 |
| Storage account ID | string | L'ID dello storage account da cui vengono letti i costi esportati | mystorageaccount |
| Cost from Billing storage | boolean | Da attivare se i costi vengono letti dallo storage di billing | false |
| usageAggregation | boolean | Indica se l'aggregazione per "usage" è abilitata per la sottoscrizione. Quando questa spunta viene abilitata i costi del sottosistema verranno raggruppati per Tipologia risorsa | false |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | 5 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

##### Gruppo di sottosistemi Google Cloud

Per consentire alla Movincloud di sfruttare tutte le potenzialità offerte dal provider “Google Cloud” è stata inserita la possibilità di configurare dei gruppi di sottosistemi e la possibilità di importare il file generato dalla console del provider così da semplificare l’inserimento dello stesso.

Durante la creazione di un provider selezionando la tipologia “Google Cloud”  possiamo notare la presenza di 2 campi esclusivi per il provider:

1. Un box di conferma per indicare alla Movincloud se il provider in inserimento è un gruppo di sottosistemi.
2. Un box dove, cliccando all’ interno sarà possibile, tramite la finestra di selezione file di windows inserire il file di tipo “JSON” esportato direttamente dalla console Google.

![Parametri specifici di Google Cloud](assets/images/extract/media/image75.png)

I parametri specifici del gruppo di sottosistemi Google da inserire sono esposti nella tabella:

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| serviceAccount | object | File di connessione generato dalla console Google | service_account.json |
| costExportProjectId | string | Inserire l’id del dataset da utilizzare per il recupero delle informazioni | Projectid.dataset.table |
| usageAggregation | boolean | Indica se l'aggregazione per "usage" è abilitata per la sottoscrizione. Quando questa spunta viene abilitata i costi del sottosistema verranno raggruppati per Tipologia risorsa | false |
| Cost from USD currency | Boolean | Indica se il costo finale è calcolato dal prezzo in USD o EUR | true |
| providerPriceDiscount (solo se costInUSD è true) | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi in USD del provider per tutte le risorse | 30 |
| generateByCMP | Boolean | Indica se recuperare i costi di tutti i progetti dell’account di fatturazione o solamente del progetto corrente | true |
| catalogPriceDiscount | integer | Inserisci qui uno sconto/maggiorazione da applicare sui prezzi del catalogo per tutte le risorse che non hanno una relazione Movincloud | -20 |
| odlID | string | Inserisci qui l'id dell'ordine di lavoro che verrà associato al sottosistema e verrà inserito come tag su tutte le risorse del sottosistema | ODL001 |
| dayCost | int | Inserire il numero di giorni precedenti alla data di creazione dei quali bisogna recuperare i costi al primo avvio del sottosistema | 15 |

!!! warning "Abilitazioni obbligatorie"

    I seguenti servizi devono essere ablitiati sul service account utilizzato:

    - bigquery.googleapis.com
    - cloudresourcemanager.googleapis.com
    - cloudasset.googleapis.com
    - cloudbilling.googleapis.com
    - compute.googleapis.com
    - container.googleapis.com
    - monitoring.googleapis.com

Il campo “ServiceAccount” può essere inserito automaticamente effettuando l’upload del file o manualmente inserendo i campi disponibili nel form.

Dopo aver configurato un gruppo di sottosistemi esso verrà visualizzato sia nella lista dei cloud provider, sia nella pagina dei gruppi.

![Visualizzazione dei gruppi di sottosistemi](assets/images/extract/media/image76.png)

Dalla pagina di “Cloud System” del modulo di “Administration” portare il selettore “Show” su “Subsystem groups”, dove verrà visualizzata la lista dei gruppi configurati nel tenant.

All’interno della pagina è possibile effettuare le stesse operazioni di visualizzazione modifica e eliminazione dei gruppi effettuate sulla pagina dei “Cloud Provider” .

![Accesso ai gruppi di sottosistemi](assets/images/extract/media/image77.png)

Accedendo ad un gruppo di sottosistemi in modalità “View” scorrendo in basso nella pagina possiamo visualizzare la lista dei sottosistemi presenti nel provider e le relative informazioni sullo status:

- In verde possiamo notare un sottosistema configurato correttamente nel provider e che la Movincloud provvede ad inserire automaticamente nel sistema e sarà visibile nella sezione “Cloud Providers” e in tutte le funzionalità della Movincloud.
- In rosso possiamo notare un sottosistema configurato in maniera errata che, dopo le opportune modifiche dalla console di “Google Cloud”, potrà essere accettato dalla Movincloud.

![Visualizzazione sottosistemi del gruppo](assets/images/extract/media/image78.png)

### SIEM

L’utente può creare un provider di tipo SIEM selezionando la voce dedicata ai SIEM nel menu della funzionalità “Administration”. Dalla pagina “Cloud SIEMs”, in alto a destra, cliccare sull'hamburger menu e poi cliccare su “Attach a SIEM”

![Creazione di un cloud provider SIEM](assets/images/extract/media/image79.png)

All’interno della pagina “Add SIEM” , compilare il nome e selezionare il tipo nella sezione “General properties”; l’unico tipo disponibile è “SENTINEL”. Dopo aver fatto questo, compilare tutti i campi della sezione “SIEM’s properties”, tutti obbligatori, seguendo la tabella:

![Compilazione del form per la creazione di un provider SIEM](assets/images/extract/media/image80.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId \* | string | Identificativo univoco del SIEM al quale connettersi , Fornito dal SIEM durante la registrazione dell'applicazione | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| clientSecret \* | password | Il secret da utilizzare per la connessione, fornito dal SIEM durante la registrazione dell'applicazione | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| resourceGroup \* | string | Il gruppo di risorse Azure in cui è ospitato il SIEM | myGroup |
| subscriptionId \* | string | L'ID sottoscrizione Azure associata al SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| tenantId \* | string | L'ID tenant Azure associato al SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| workspaceID\* | string | L'ID dell'area di lavoro Log Analytics associata al SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| workspaceName\* | string | Il nome dell'area di lavoro Log Analytics associata al SIEM | theWorkspaceName |

Infine, in basso a destra, cliccare sul pulsante “Save”. Dopodiché, in basso appare un popup di avvenuta creazione del SIEM e l’utente viene reindirizzato all’interno della lista dei SIEM.

#### Visualizzazione, modifica ed eliminazione

Per visualizzare un SIEM, in corrispondenza di un suddetto, cliccare sul menu “tre punti” e poi cliccare su “Show” . A questo punto, l’utente si ritrova all’interno della pagina “Show SIEM” in cui è possibile visualizzare ma non modificare i dati . Dopo aver visualizzato i dati, in basso a destra, cliccare sul pulsante “Close”.
Fatto questo, l’utente si ritrova all’interno della lista dei SIEM.

![Accesso al SIEM in modalità visualizzazione](assets/images/extract/media/image81.png)

![SIEM in modalità visualizzazione](assets/images/extract/media/image82.png)

Per modificare un SIEM, in corrispondenza di un suddetto, cliccare sul menu “tre punti” e poi cliccare su “Edit” . A questo punto, ci si ritrova all’interno della pagina “Edit SIEM” in cui è possibile modificare i campi .

Dopo aver modificato i campi di interesse, in basso a destra, cliccare sul pulsante “Update”. Fatto ciò, in basso appare un popup di avvenuta modifica del SIEM e l’utente si ritrova all’interno della lista dei SIEM.

![Accesso al SIEM in modalità edit](assets/images/extract/media/image83.png)

![SIEM in modalità edit](assets/images/extract/media/image85.png)

Per eliminare un SIEM, in corrispondenza di un suddetto, cliccare sul menu “tre punti” e poi cliccare su “Delete” . A questo punto appare una modale in cui è necessario cliccare sul pulsante “Remove” . Fatto questo, il SIEM non è più presente all’interno della lista.

![Opzione per eliminare un SIEM "Delete"](assets/images/extract/media/image86.png)

![Conferma per eliminare un SIEM](assets/images/extract/media/image87.png)

### Secrets Managers

L’utente può creare un secret manager selezionando la voce dedicata ai Secrets Managers nel menu della funzionalità “Administration”.

Dalla pagina “Secrets Managers list”, in alto a destra, cliccare sull'hamburger menu e poi cliccare su “Add a Secrets Manager”
![Aggiunta di un nuovo Secret Manager](assets/images/extract/media/image88.png)

Qui un esempio di form nel caso di aggiunta di un Secret manager dal provider di tipo Azure (selezionabile dal dropdown “Type” in alto nella pagina).

Dopo aver inserito tutti i parametri richiesti, in basso, cliccare il tasto “Save” per concludere l’inserimento e l’utente viene reindirizzato alla lista dei “Secret manager” dove è possibile visualizzare il componente appena creato.

!!! info "Cosa recupera la Movincloud dal secret manager"

    La Movincloud raccoglie l’inventario degli elementi gestiti dal secret manager — segreti, chiavi, certificati e set di cifratura dei dischi — rendendoli consultabili nelle funzionalità di sicurezza. Vengono raccolti i metadati degli elementi, non i valori dei segreti.

#### Azure key vault

I parametri specifici  per un Azure key vault da inserire sono esposti nella tabella:

![Maschera di configurazione Azure key vault](assets/images/extract/media/image89.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| clientId \* | string | Identificativo univoco del key vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| clientSecret \* | password | Una chiave segreta utilizzata per autenticare l'applicazione con il Key Vault | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| resourceGroup \* | string | Il gruppo di risorse Azure in cui è ospitato il Key Vault | resoruceGroupName |
| subscriptionId \* | string | L'ID sottoscrizione Azure associata al Key Vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| tenantId \* | string | L'ID tenant Azure associato al Key Vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| privateUrl \* | string | URL privato di accesso al key Vault | <https://vault.azure.net/vault> |

#### Google Secret Manager

I parametri specifici  del Google Secret Manager da inserire sono esposti nella tabella seguente:

![Maschera di configurazione Google Secret Manager](assets/images/extract/media/image90.png)

Vengono indicati con \* i parametri obbligatori

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| kmsProjectId **\*** | string | l'ID del progetto Google Cloud Platform (GCP) associato al servizio Google Cloud Key Management Service (KMS). | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| serviceAccount \* | object | File di connessione generato dalla console Google | service_account.json |

È possibile inserire manualmente sul form visualizzato i parametri  presenti nel file “service_account.json” se non si vuole effettuarne l’upload, tutti i parametri sono obbligatori:

| **Nome** | **Tipo** | **Descrizione** | **Esempio** |
|----|----|----|----|
| Type | string | Inserire il nome della tipologia di autenticazione configurata | service_account |
| project_id \* | string | Inserisci qui l'id univoco del progetto associato al service account | Theproject-367810 |
| private_key_id \* | string | Inserisci qui l'id univoco della chiave privata del service account | 55cb5cf903ee93ea1e9c294a07e46e0af0633e6 |
| private_key \* | password | Contiene la chiave privata del service account in formato PEM. È fondamentale per l'autenticazione del service account alle API di Google Cloud | -----BEGIN PRIVATE KEY-----MIIJQgIBADANB… |
| client_email \* | string | L'indirizzo email univoco del service account. È utilizzato per identificare il service account quando si autentica alle API di Google Cloud | <user@dominio.com> |
| client_id \* | string | L'ID client del service account. È un identificatore univoco utilizzato per identificare il service account in Google Cloud | 104822473261100667392 |
| auth_uri \* | string | L'URI utilizzato per l'autenticazione del service account alle API di Google Cloud | <https://accounts.google.com/o/oauth2/auth> |
| token_uri \* | string | L'URI utilizzato per ottenere un token di accesso per il service account | <https://oauth2.googleapis.com/token> |
| auth_provider_x509_cert_url\* | string | L'URL del certificato X.509 utilizzato per l'autenticazione del service account | <https://www.googleapis.com/oauth2/v1/certs> |
| client_x509_cert_url \* | string | L'URL del certificato X.509 nel client | <https://www.googleapis.com/robot/v1/metadata/f543/myserviceaccount%40projectName.gserviceaccount.com> |

#### Visualizzazione, modifica ed eliminazione di un sistema

È possibile visualizzare i dati di un Secret manager, all’interno della lista, cliccando sul menu “tre punti” in corrispondenza di un manager, e successivamente su “Show” .

![Accesso al manager in modalità visualizzazione](assets/images/extract/media/image91.png)

In questa pagina è possibile visualizzare la configurazione del Provider .

![manager in modalità visualizzazione](assets/images/extract/media/image92.png)

Per tornare alla pagina dei Secret manager, in basso a sinistra, cliccare sul pulsante “Close”.

A questo punto, l’utente si ritroverà all’interno della pagina dei Secret manager.

Per modificare i dati di un Secret manager all’interno della lista, cliccare sul menu “tre punti” in corrispondenza di un Cloud Provider, e cliccare su “Edit” .

![Accesso al manager in modalità edit](assets/images/extract/media/image93.png)

Fatto ciò, l’utente si ritroverà all’interno della pagina del Cloud Provider in modalità edit in cui è possibile modificare i dati. Per tornare alla pagina dei Cloud Provider, in basso a sinistra, cliccare sul pulsante “Save”. A questo punto, l’utente si ritroverà all’interno della pagina dei Cloud Provider.

Per eliminare un "Secret manager", all’interno della lista, cliccare sul menu “tre punti” in corrispondenza di un Secret manager, e cliccare su “Delete” .
![Avvio per l'eliminazione di un Secret manager](assets/images/extract/media/image94.png)

Fatto ciò, apparirà una modale in cui è necessario cliccare sul pulsante “Remove”
![Conferma eliminazione del Secret manager](assets/images/extract/media/image95.png)

A questo punto, il Secret manager non sarà più presente all’interno della lista e verrà lanciato il flusso di rimozione asset sul resource-manager.

### Backup

Viene data la possibilità all’ utente di inserire all’ interno della Movincloud una connessione con un sistema di backup per permettere successivamente il recupero e la visualizzazione delle informazioni relative ai backup e alle operazioni effettuate.

Per accedere a questa funzionalità è necessario selezionare la voce dedicata ai sistemi di backup nel menu della funzionalità “Administration” .

Verremo riportati alla pagina “Backup Systems' list”, che contiene la lista di tutti i sistemi di backup configurati; cliccando sul menù presente sulla destra e selezionando “Add Backup System” sarà possibile aggiungerne uno nuovo

![Accesso ai sistemi di backup](assets/images/extract/media/image96.png)

In questa pagina si assegna un nome al sistema di backup e se ne sceglie il tipo. Per il tipo “CommVault” i parametri di connessione sono l’IP privato, il nome utente e la password; per il tipo “PSN CommVault” si aggiungono la porta, il database e il nome della tabella. Dopo averli inseriti possiamo cliccare sul pulsante “Test Connection” per confermare il corretto inserimento dei dati e successivamente confermare l’inserimento tramite il pulsante “Save”.

![Creazione della connessione ad un sistema di backup](assets/images/extract/media/image97.png)

### Confidential computing

Nella sezione di Confidential Computing viene data la possibilità all’ utente di inserire all’ interno della Movincloud una connessione ad un servizio di “Remote Attestation” per il controllo e la visualizzazione delle informazioni relative allo stato di confidenzialità delle macchine gestite dal servizio

Per accedere a questa funzionalità è necessario selezionare la voce “Confidential Computing” nel menu della funzionalità “Administration” .

Verremo riportati alla pagina che contiene la lista di tutti i servizi di “Remote attestation” configurati e cliccando sul menù presente sulla destra sarà possibile aggiungere un a nuova connessione .

![Accesso a Confidential Computing](assets/images/extract/media/image98.png)

In questa pagina , dopo aver inserito il nome da assegnare al servizio e i parametri di connessione (url del server di remote attestation, utenza e password) possiamo cliccare sul pulsante “Test Connection” per confermare il corretto inserimento dei dati e successivamente confermare l’inserimento tramite il pulsante “Save”.

![Creazione della connessione ad un servizio “Remote Attestation”](assets/images/extract/media/image99.png)

### Progetti

La sezione “Projects” permette di organizzare i sottosistemi in un albero di nodi, per rappresentare la struttura con cui vengono suddivise le risorse del tenant.

![Accesso a “Projects”](assets/images/extract/media/AD04.png)

L’albero parte dal tenant e utilizza tre tipologie di nodo: cartella, progetto e sottosistema. Le regole di composizione sono:

- Nel tenant si possono inserire cartelle e progetti.
- In una cartella si possono inserire altre cartelle e altri progetti.
- In un progetto si possono inserire solo i sottosistemi già configurati nella sezione “Cloud Systems”.

Il campo in alto filtra l’albero per nome. Cliccando sul menu “tre punti” di un nodo è possibile aggiungere un nodo figlio, visualizzarlo, modificarlo ed eliminarlo: sui sottosistemi non sono disponibili l’aggiunta e la modifica, perché dipendono dalla configurazione del sottosistema, e il nodo del tenant non può essere eliminato né modificato. Dopo la creazione il nodo può richiedere qualche secondo prima di comparire nell’albero.

![Menu di un progetto](assets/images/extract/media/AD05.png)

!!! info "A cosa serve l’albero dei progetti"

    L’albero non è soltanto una rappresentazione: i permessi assegnati sui suoi nodi determinano quali sottosistemi un utente vede nelle altre funzionalità della Movincloud (inventario, costi, sicurezza). Assegnare un utente a un progetto equivale quindi a dargli visibilità sui sottosistemi contenuti in quel progetto, mentre un permesso su un nodo non si estende né ai nodi superiori né a quelli allo stesso livello.

    Quando un nodo viene creato, l’utente che lo ha creato riceve il permesso su quel nodo, senza propagazione ai nodi sottostanti: gli altri utenti, e i nodi figli aggiunti successivamente, richiedono assegnazioni esplicite.
