# **Welcome to the book-and-drive wiki!**
<br>

## **Sezione introduttiva**

### Project idea:
Per la project idea, si rimanda alla breve introduzione al progetto presente nel file di "product backlog" presente in seguito.

### Team members:

Composta Elisa
Lorenzetti Andrea
Scevaroli Simone
Zeni Luca

### Links
===========link alla repo, a apiary e a heroku==========
<br>

## **Sezione generale**

### Organizzazione repository:

Il file "index.js" serve a connettersi al mongodb locale e a mettersi in ascolto in una porta specifica (nel nostro caso la 8080).
Successivamente nella cartella "app" troviamo il file "app.js", che contiene tutti i midllewares e i file da richiamare per fare il parsing corretto con le route, i suddetti file contenenti le api che gestiscono le route e infine la cartella "models" contenente gli "schema" di mongodb.

### Strategia di branching:

La strategia scelta per questo progetto è la "git feature branch workflow" in quanto risponde alle nostre esigenze di mantenere sempre il codice nel "main" branch funzionante e ci permette di dividere le feature da implementare tra i vari membri del gruppo, ognuno dei quali lavorerà su branch specifici a seconda di ciò che gli è stato assegnato.

### Product Backlog:

Di seguito il link alla Milestone #4:
========link alla milestone 4=============

### Definizione di "done":

Durante i primi meeting, è stato definito il concetto di "done" adottato dal team durante tutto lo sviluppo software dell'applicazione.
Una feature è nello stato "done" quando:
- Il codice è stato testato e risulta funzionante
- Il codice è ben commentato affinché ogni membro del gruppo capisca in breve tempo cosa faccia una particolare funzione
- Deve essere stato fatto il commit e il merge del codice del branch "main"
- La documentazione su apiary è stata svolta
- Le api rispettino le interfacce (dati in input) e la tipologia dell'output definita a priori dal team
<br>

## **Sezione Sprint #1**

### Goal:
Il goal per questo primo sprint è quello di fare il deploy di una versione base e perfettamente funzionante dell'applicazione, contenente solo alcune delle funzionalità (quelle che il team ha definito come "prioritarie" dandogli dunque maggiore priorità nel product backlog) disponibili una volta terminato anche il secondo sprint. 