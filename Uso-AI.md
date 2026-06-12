# Dichiarazione uso strumenti AI
 
## Strumenti utilizzati
 
- **Claude**

## Per quali attività
 
### Scrittura dei test JUnit 5
Generazione della struttura iniziale dei casi di test, scelta degli scenari
da coprire e dei valori di boundary. Ogni test è stato poi letto, compreso
e validato manualmente prima di essere incluso nella suite.
 
### Scrittura dei Javadoc
Bozza automatica dei commenti su classi e metodi pubblici. Il testo è stato
revisionato e adattato per rispecchiare fedelmente il comportamento reale del codice.

### Miglioramenti grafici
Progettazione e implementazione di funzionalità visive avanzate: simboli Unicode per terreni e classi unità, barre HP sulla griglia, numeri di danno fluttuanti con animazione, effetto pulsante sulla selezione, forme geometriche classe-specifiche (cerchio/stella/triangolo) con ombra, e centralizzazione di tutti gli stili in un foglio CSS esterno. Ogni scelta è stata rivista e adattata al contesto del progetto.
 
### Ricerca e analisi di bug
L'AI è stata consultata per individuare la causa di comportamenti inattesi
(es. desincronia degli eventi UI, errori di serializzazione JAXB).
Le soluzioni proposte sono state valutate e integrate solo dopo verifica manuale.
 
## Livello di intervento personale
 
Il codice generato non è mai stato usato direttamente senza lettura.
Per ogni classe generata: lettura completa, comprensione della logica,
verifica del comportamento tramite i test, correzioni manuali dove necessario.
La struttura finale del progetto riflette scelte personali su come
organizzare le responsabilità, non semplicemente quanto proposto dall'AI