# **Welcome to the book-and-drive wiki!**
<br>

## **Sezione introduttiva**

### Project idea:
Questo progetto si propone di implementare un gestionale finalizzato a digitalizzare le principali mansioni di una scuola guida. In particolare l’obiettivo è quello di rendere semplice e rapida la gestione delle prenotazioni delle guide pratiche.

### Team members:

Cognome Nome | Matricola | Account Github |
--- | --- | --- |
Composta Elisa | 209077 | elisacomposta
Lorenzetti Andrea | 209548| andrea-lorenzetti |
Scevaroli Simone  | 209427 | simonescevaroli |
Zeni Luca | 210554 |ZeniiL |

### Links
===========link alla repo, a apiary e a heroku==========
<br><br><br>

## **Sezione generale**

### Organizzazione repository:

Il file _index.js_ serve a connettersi al mongodb locale e a mettersi in ascolto in una porta specifica (nel nostro caso la 8080).<br>
Successivamente nella cartella _app_ troviamo il file _app.js_, che contiene tutti i midllewares e i file da richiamare per fare il parsing corretto con le route, i suddetti file contenenti le api che gestiscono le route e infine la cartella _models_ contenente gli "schema" di mongodb.<br>
La cartella _static_ contiene i file necessari alla realizzazione della UI.<br>

### Strategia di branching:

La strategia scelta per questo progetto è la "git feature branch workflow" in quanto risponde alle nostre esigenze di mantenere sempre il codice nel _main_ branch funzionante e ci permette di dividere le feature da implementare tra i vari membri del gruppo, ognuno dei quali lavorerà su branch specifici a seconda di ciò che gli è stato assegnato.

### Product Backlog:

È possibile visionare il backlog 
[qui](https://docs.google.com/spreadsheets/d/1SgFjDgSlsyIYh5enhXKvNeZgdLvCBn1SoT6J_6K_yMU/edit#gid=0)
.
<br>

### Definizione di _done_:

È stato definito il concetto di _done_ adottato dal team durante tutto lo sviluppo software dell'applicazione.
Una feature è nello stato _done_ quando:
- Il codice è stato testato e risulta funzionante rispetto al suo scopo, definito nella documentazione di progettazione delle user stories
- Il codice è ben commentato affinché ogni membro del gruppo capisca in breve tempo cosa faccia una particolare funzione
- Le API utilizzate sono state documentate su APIary
- Deve essere stato fatto il merge del codice nel branch _main_ 
<br><br><br>

## **Sezione Sprint #1**

### Goal:
Il goal per questo primo sprint è quello di sviluppare e documentare le API e le relative UI per alcune delle funzionalità tra quelle che saranno disponibili al termine del secondo sprint.
Queste sono state scelte coerentemente rispettando il carico del 70% della capacità di lavoro del team durante lo sprint #1 e basandosi inoltre sulla priorità definita nel product backlog.

