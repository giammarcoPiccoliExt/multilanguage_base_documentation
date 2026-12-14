# Provisioning

Il provisioning è una delle funzionalità più importanti di Movincloud: attraverso i suoi moduli è possibile allocare risorse runtime all’interno dei provider gestiti dalla piattaforma.

Perché una risorsa sia provisionabile, nel catalogo Movincloud deve esistere una relazione tra la risorsa e la corrispondente risorsa di catalogo del provider.

Per accedere alla funzionalità, cliccare sull’icona del menu in alto a sinistra e selezionare la voce “Provisioning”. Come mostrato in figura:

![Accesso al Provisioning](assets/images/extract/media/image6.png)

Il menu della funzionalità comprende la “Dashboard”, le pagine di provisioning delle risorse (“Virtual Machines”, “Data Stores”, “Kubernetes” e le voci raccolte sotto “Networking” e “Security”), le immagini “Edge”, i “Services” e le “Blueprints”.

### Dashboard

Entrando nella funzionalità si apre la “Dashboard”, che riepiloga i provisioning effettuati nel sistema. Il pulsante “Refresh” in alto a destra ricarica grafici e tabella.

In alto sono presenti quattro schede: la prima riporta il totale dei provisioning sottoscritti, le altre tre il totale di “Resources”, “Services” e “Blueprints”. Cliccando una di queste tre schede, la tabella in fondo alla pagina passa alla categoria corrispondente.

Seguono i grafici: un grafico a barre con il totale dei provisioning suddivisi per tipologia e tre grafici ad anello con lo stato dei provisioning di ciascuna categoria.

![Grafici della pagina Provisioning](assets/images/extract/media/image282.png)

In fondo alla pagina, la sezione “Subscribed provisioning” mostra i risultati in tabella. Le tab sopra la barra dei filtri scelgono la categoria da visualizzare: “Resources”, “Services”, “Workflows” e “Blueprints”.

I due pulsanti a destra della barra dei filtri avviano la ricerca e azzerano i filtri, e i filtri attivi vengono riepilogati sotto la barra. I filtri disponibili dipendono dalla tab selezionata:

- su “Resources” si filtra per tipo di risorsa e, per i tipi che li prevedono, con i pulsanti di selezione del sottotipo;
- su “Services” è disponibile la casella “Hide blueprint-related records”, utile per escludere dalla lista i provisioning generati come sottoprocessi di una blueprint;
- su “Workflows” si sceglie il flusso dalla tendina “Flow”.

![Filtri e tab della dashboard](assets/images/extract/media/image283.png)

### Specifiche della tabella Provisioning

#### “Resources” e “Services”

La tabella riporta le informazioni generali di ogni provisioning effettuato e il suo stato, che può essere “Started”, “Running”, “Completed”, “Failed”, “Canceled” o “Uninstalled”.

![Tabella dei provisioning](assets/images/extract/media/image284.png)

Dalla tabella è possibile:

- cliccare la riga di un provisioning fallito per modificarlo e rieseguirlo;
- cliccare “Output Message” per leggere la risposta ricevuta dal modulo Terraform;
- cliccare “State” per visualizzare il grafo e la lista delle risorse provisionate;
- cliccare “Output Files” per scaricare i file restituiti dalla lavorazione;
- eliminare il provisioning dalla lista, confermando l’operazione nella finestra che viene proposta.

“Output Message” e “State” aprono il contenuto in un riquadro sotto la riga.

![Log restituito da Terraform](assets/images/extract/media/image285.png)

![Grafo delle risorse provisionate](assets/images/extract/media/image286.png)

#### Disinstallazione dei servizi HELM

Sulla tab “Services”, i servizi installati con Helm e completati correttamente hanno a disposizione il pulsante “Uninstall (only Helm scripts)”, con l’icona “Stop”.

![Disinstalla servizio HELM](assets/images/extract/media/20250605001.png)

Cliccando il pulsante viene chiesta conferma: confermando, Movincloud elimina tutte le risorse Helm deployate nel namespace indicato e il provisioning passa in stato “Uninstalled”.

![Conferma della disinstallazione](assets/images/extract/media/20250605002.png)

#### “Blueprints”

!!! info "Nota"
    Le immagini di questa sezione non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

Sulla tab “Blueprints” i risultati sono divisi in due tab: “To be completed” e “Completed/Failed”.

![Tabella dei provisioning blueprint](assets/images/extract/media/image287.png)

Cliccando una riga si apre il dettaglio del provisioning della blueprint.

Se la blueprint è da completare, si apre la pagina di gestione descritta nel paragrafo *Pagina di gestione di una blueprint*, dove si eseguono le operazioni necessarie al completamento.

![Blueprint da completare](assets/images/extract/media/image288.png)

Se invece la blueprint è completata, si apre la stessa pagina, ma nel pannello “Tasks” non c’è più nulla da lavorare.

![Blueprint completata](assets/images/extract/media/image289.png)

#### “Workflows”

Sulla tab “Workflows” i risultati sono divisi nelle tab “Workflows to be completed” e “Completed/Failed Workflows”, e per ogni workflow la tabella indica il flusso e la fase raggiunta. Il pulsante “Continue” riprende un workflow pronto per lo step successivo; la colonna “Launched Provisioning” apre l’elenco dei provisioning già eseguiti dal workflow, da cui si raggiungono il log di Terraform, lo stato Terraform e i file di output.

### Creazione di un provisioning

#### Provisioning di risorse

Le voci “Virtual Machines”, “Data Stores”, “Kubernetes” e quelle raccolte sotto “Networking” e “Security” mostrano l’elenco delle risorse provisionabili di quel tipo, così come sono definite nel catalogo Movincloud. Se l’elenco è vuoto, nel catalogo non esiste ancora una relazione con una risorsa del provider.

Le operazioni sono identiche per tutte queste voci: cambiano soltanto i parametri da inserire durante la creazione.

![Elenco delle risorse provisionabili](assets/images/extract/media/image290.png)

Per avviare il provisioning, cliccare la riga della risorsa desiderata: si apre la procedura guidata in tre passi, “Subsystem”, “Config” e “Plan”. Le intestazioni dei tre passi sono cliccabili e permettono di tornare su un passo già compilato.

Nel passo “Subsystem” selezionare dal menu a tendina il sottosistema di destinazione, dove le risorse verranno provisionate. Una volta selezionato, a destra compare una scheda con le caratteristiche della risorsa che verrà provisionata; se il sottosistema non è supportato o presenta dei problemi, viene segnalato con un messaggio e non è possibile proseguire. Cliccare “Next” per passare al secondo passo.

![Selezione del sottosistema](assets/images/extract/media/image291.png)

Nel passo “Config” compilare il form con i parametri della risorsa. Il pulsante “Reset” azzera tutti i campi, “Submit” valida i dati e porta al terzo passo.

Quando il form è diviso in più pagine, in cima compaiono i passi della configurazione con l’indicazione della pagina corrente, e i pulsanti “Back” e “Next” permettono di spostarsi tra le pagine: “Submit” compare sull’ultima.

![Compilazione del form di provisioning](assets/images/extract/media/image293.png)

Il passo “Plan” mostra il piano di provisioning restituito da Terraform, con tutti i parametri delle risorse che verranno configurate, e sotto la previsione dei costi.

!!! info "Nota"
    Le immagini che seguono non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

![Piano di provisioning e previsione dei costi](assets/images/extract/media/image294.png)

In basso a destra sono presenti tre pulsanti: “Back” torna al passo “Config” per modificare i parametri, “Reset” riporta all’inizio della procedura e “Apply” invia la richiesta di provisioning.

Dopo l’“Apply” si viene riportati alla dashboard, dove si segue l’avanzamento del provisioning appena richiesto. A operazione completata, la risorsa compare nell’inventario dopo alcuni minuti.

![Dashboard con il nuovo provisioning](assets/images/extract/media/image295.png)

#### Provisioning di servizi

La voce “Services” mostra i servizi disponibili a catalogo come un elenco di schede. Ogni scheda riporta nome, categorie, descrizione e tipo di script del servizio, e il menu a tendina “Service version to deploy” permette di scegliere quale versione pubblicata sottoscrivere. I filtri in alto cercano per testo, per categoria e per tag.

Il pulsante “Service instances”, in alto a destra, apre l’elenco in sola lettura di tutti i servizi già ordinati, con il loro stato.

![Elenco dei servizi disponibili](assets/images/extract/media/image296.png)

Cliccare “Subscribe” sulla scheda del servizio desiderato: si apre la pagina d’ordine. In alto sono riportati il nome del servizio, il tipo di consegna — “Terraform”, “Ansible”, “Bicep”, “Kubernetes manifests”, “Helm”, “GitOps”, “Azure Pipeline” o “Managed Service” — il motore che lo esegue e i passi previsti.

I parametri da compilare e la presenza dell’anteprima dipendono dalla tipologia del servizio: i paragrafi che seguono descrivono una tipologia per volta.

![Sottoscrizione di un servizio](assets/images/extract/media/image297.png)

##### Servizi “Terraform”

Nel passo “Configuration” selezionare il sottosistema su cui effettuare l’operazione e compilare il form con i parametri del servizio; se il servizio non ha parametri, al posto del form viene indicato che non è necessaria alcuna configurazione.

Cliccare “Preview” per passare al passo successivo, dove il piano restituito dal modulo di provisioning è riepilogato insieme a servizio, destinazione e configurazione inserita. Cliccare “Apply” e confermare l’avvio, oppure “Back” per correggere la configurazione.

Si viene quindi riportati alla dashboard, dove il nuovo servizio compare in stato “Running” e passa poi a “Completed” o “Failed” a seconda dell’esito.

![Dashboard con i servizi sottoscritti](assets/images/extract/media/image300.png)

##### Servizi “Ansible”

Il percorso è quello dei servizi Terraform, anteprima compresa. Nel passo “Configuration”, al posto del sottosistema, vanno indicate le macchine su cui eseguire il playbook, ciascuna con nome host, utente e password.

##### Servizi “Bicep”

Il percorso è quello dei servizi Terraform, anteprima compresa. Nel passo “Configuration”, oltre al sottosistema, sono obbligatori il gruppo di risorse e la località in cui effettuare il deploy.

##### Servizi “Kubernetes manifests”

Nel passo “Configuration”, al posto del form, viene proposto l’editor dei manifest contenuti nel pacchetto, da cui è possibile aggiungere, modificare, caricare e scaricare i singoli file. Questi servizi non hanno anteprima: il pulsante in fondo alla pagina è “Start” e l’ordine parte appena inviato.

##### Servizi “GitOps”

Nel passo “Configuration” vanno indicati il cluster e il namespace di destinazione, oltre ai parametri del servizio. Anche questi servizi non hanno anteprima: si avviano con “Start”.

##### Servizi “Azure Pipeline”

Cliccare il pulsante “Subscribe” corrispondente a un servizio “Azure Pipeline”. Nel passo “Configuration” va selezionato il branch della pipeline da eseguire; il form dei parametri è costruito su quelli richiesti dalla pipeline stessa.

Compilati i parametri, cliccare “Start”: la pipeline parte subito, senza anteprima, e l’avanzamento si segue dalla dashboard.

##### Servizi “Helm”

I servizi Helm hanno una pagina d’ordine propria. Nel primo passo selezionare il cluster di destinazione e compilare “Release name” e “Namespace”, entrambi obbligatori.

![Selezione del cluster](assets/images/extract/media/image305.png)

Nella stessa pagina sono disponibili l’editor dei “Values” e il form “Guided parameters”, quando il catalogo ne definisce uno.

![Configurazione di un servizio Helm](assets/images/extract/media/image306.png)

Cliccare “Next” per aprire l’“Preview”, che riepiloga release, namespace e parametri e segnala se i values sono stati modificati rispetto a quelli del catalogo. Cliccare “Start” e confermare per avviare l’installazione; “Back” riporta alla configurazione.

![Dashboard con i servizi sottoscritti](assets/images/extract/media/image300.png)

##### Servizi “Helm” a installazione immediata

Quando un servizio Helm è immutabile, ha già il cluster indicato nel catalogo e non prevede parametri, non resta nulla da scegliere: cliccando “Subscribe” si apre una finestra che avvia l’installazione senza aprire la pagina d’ordine.
Una volta selezionato “subscribe”, il sistema avvia automaticamente il provisioning e riporta l’utente alla pagina dashboard per monitorare i risultati.

##### “Managed Service”

I Managed Service hanno una procedura guidata propria, con i passi “Plan”, “Instance name”, “Environment” e “Review”. Nel primo si sceglie il piano tra quelli pubblicati; quando il servizio ne ha uno solo, viene indicato che la configurazione è gestita dalla piattaforma. Il passo “Instance name” raccoglie il nome da assegnare all’istanza e i parametri previsti dal piano, mentre il passo “Environment” chiede dove eseguire il servizio e non compare quando il servizio ha già un ambiente predefinito valido.

Dal “Review”, confermando l’ordine, il servizio viene creato subito e il suo avanzamento si segue nell’inventario.

![Riepilogo dell’ordine](assets/images/extract/media/image304.png)

#### Provisioning di immagini “Edge”

La voce “Edge” mostra le immagini applicabili ai dispositivi edge.

![Accesso alla pagina Edge](assets/images/extract/media/image307.png)

All’apertura la pagina è vuota: selezionando un sottosistema edge dal filtro “Subsystem” compaiono tutte le immagini disponibili al suo interno.

![Immagini disponibili nel sottosistema](assets/images/extract/media/image308.png)

Selezionando un’immagine, si aprirà a destra una sezione che consente di selezionare una macchina inventariata compatibile dall’elenco.

Dopo aver selezionato una macchina, cliccare “Apply” e confermare l’operazione: si viene riportati alla dashboard, dove è possibile verificare l’esito.

!!! info "Nota"
    Le immagini che seguono non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

![Conferma del deploy Edge](assets/images/extract/media/image309.png)

#### Provisioning di “Blueprints”

La voce “Blueprints” mostra le blueprint disponibili come elenco di schede, con nome, descrizione e stato. Il pulsante “Subscribe” è disponibile soltanto sulle blueprint in stato “Ready to be deployed”: su quelle in bozza, in validazione o fallite il provisioning non è consentito.

![Elenco delle blueprint](assets/images/extract/media/image296.png)

##### Richiesta di esecuzione di una blueprint

Cliccando “Subscribe” si apre la procedura guidata nei passi “Select a subsystem”, “Fill out your parameters” e “Start provisioning”. Se la blueprint ha già un sottosistema predefinito valido, questo viene applicato automaticamente e il primo passo non compare.

![Selezione del sottosistema](assets/images/extract/media/image310.png)

Nel passo “Fill out your parameters”, i parametri della blueprint sono divisi tra obbligatori e opzionali; i campi contrassegnati con l’asterisco vanno compilati per poter proseguire.

![Inserimento dei parametri](assets/images/extract/media/image311.png)

Nel passo “Start provisioning” viene mostrato l’esito dell’avvio e, dopo pochi secondi, si viene reindirizzati alla dashboard filtrata sui provisioning blueprint da completare.

![Richiesta inviata con successo](assets/images/extract/media/image312.png)

##### Pagina di gestione di una blueprint

Per lavorare una blueprint, selezionarla tra i “To be completed” della dashboard: si apre la pagina di gestione, suddivisa nei pannelli

- “Process Diagram”, che rappresenta graficamente gli step della blueprint e segnala quello in esecuzione;
- “Variables”, con i parametri inseriti manualmente o calcolati durante l’esecuzione;
- “Tasks”, da cui si gestiscono gli step che richiedono un intervento manuale;
- “Subprocesses”, con lo stato delle operazioni automatiche già eseguite.

Il pulsante “Abort execution” interrompe la blueprint, previa conferma, ed è utilizzabile solo quando non ci sono sottoprocessi ancora in corso.

![Pagina di gestione della blueprint](assets/images/extract/media/image313.png)

###### Step automatici

Degli step automatici il sistema gestisce creazione e configurazione delle risorse e deploy delle applicazioni. Il loro stato e il loro esito sono visibili nel pannello “Subprocesses”, dove i pulsanti a destra di ogni riga permettono di consultare il messaggio di output e di scaricarne il contenuto.

![Pannello dei sottoprocessi](assets/images/extract/media/image314.png)

###### Step manuali

!!! info "Nota"
    Le immagini di questa sezione non sono state aggiornate: alla data di questa revisione non è disponibile un ambiente da cui acquisire nuovi screenshot.

Gli step che richiedono un intervento compaiono nel pannello “Tasks”. Per lavorarli occorre prima prenderli in carico con “Claim”.

![Presa in carico di un task](assets/images/extract/media/image315.png)

Si apre la finestra “Confirm claim”: cliccando “Yes” il task viene assegnato all’utente e non può più essere lavorato da altri.

![Conferma della presa in carico](assets/images/extract/media/image316.png)

A presa in carico avvenuta, sotto il nome del task è indicato l’assegnatario e sono disponibili due pulsanti: “Unclaim”, che riporta il task tra quelli disponibili, e “Complete”, che apre il form dell’intervento manuale.

![Pulsanti di gestione del task](assets/images/extract/media/image317.png)

Cliccando “Unclaim” viene chiesta conferma nella finestra “Confirm unclaim”: confermando con “Yes”, il task torna disponibile e un altro utente può prenderlo in carico.

![Rilascio del task](assets/images/extract/media/image318.png)

Il form si apre con il messaggio “Manual intervention required” e contiene uno o più campi definiti nella blueprint: numerici, di testo, booleani oppure di tipo data. Compilati i campi, cliccare “Complete” per confermare.

![Campi numerici nel form di un task](assets/images/extract/media/image319.png)

![Campi di testo nel form di un task](assets/images/extract/media/image320.png)

Nei campi di tipo data il giorno e l’ora si scelgono dal calendario.

![Campo data in un task](assets/images/extract/media/image322.png)

Completato il task, il diagramma di processo si aggiorna e lo step successivo della blueprint risulta attivo.

![Step successivo attivo](assets/images/extract/media/image321.png)

La procedura è la stessa per tutti i task manuali: qualunque sia il tipo di dato da inserire, il task va sempre prima preso in carico.

Tra i campi dei task manuali può essere presente un campo a scelta multipla, che determina il percorso del flusso.

![Campo Multi-choice](assets/images/extract/media/image323.png)

È un campo di sola selezione: non si può inserire un valore libero, si sceglie tra le opzioni previste. Quali siano, e quale percorso attivino, lo stabilisce la blueprint; in quella della figura, per esempio, sono tre: “Repeat” riesegue gli step precedenti, “Insert date” passa allo step successivo ed “End” conclude l’esecuzione senza altre operazioni.

![Valori del campo Multi-choice](assets/images/extract/media/image324.png)

![Percorsi del flusso al variare della scelta](assets/images/extract/media/image325.png)

Completati tutti gli step, il diagramma di processo mostra il flusso concluso e nel pannello “Tasks” non è più possibile prendere in carico operazioni; nel pannello “Subprocesses” resta consultabile l’esito di tutti gli step automatici.

![Blueprint completata](assets/images/extract/media/image326.png)

### Modifica di un provisioning effettuato

Per un provisioning che è stato effettuato e risulta fallito può essere corretto e rieseguito. La modifica è disponibile solo per i provisioning di tipo “Resources”.

Per avviarla, cliccare la riga del provisioning fallito nella tabella della dashboard.

![Avvio della modifica di un provisioning](assets/images/extract/media/image327.png)

Si apre il passo “Configuration” della procedura, con i parametri inseriti in precedenza già compilati; il passo “Subsystem” non è modificabile.

![Parametri di configurazione](assets/images/extract/media/image328.png)

Dopo aver corretto i parametri, cliccare “Submit” per passare al passo “Plan” e quindi “Apply” per inviare la nuova richiesta: si viene riportati alla dashboard, dove si verifica l’esito della nuova esecuzione.

![Riepilogo provisioning e tabella dei costi](assets/images/extract/media/image330.png)
