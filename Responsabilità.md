# Responsabilità del sistema
 
Il sistema è diviso in quattro aree di responsabilità principali, organizzate in package separati che non creano dipendenze circolari.
 
## Model — rappresentazione del dominio
Contiene le entità del gioco: unità, mappa, abilità, stato di gioco.
Non dipende da nessun altro package del progetto.
Nessuna classe del model conosce JavaFX o la logica di persistenza.
 
## Controller — logica applicativa
Coordina le azioni del giocatore e dell'IA, valida le mosse,
gestisce il ciclo dei turni e notifica la view tramite eventi.
Dipende solo dal model, mai dalla view o dalla persistenza.
 
## View — interfaccia grafica
Mostra lo stato del gioco e raccoglie gli input del giocatore.
Dipende dal controller tramite interfaccia, non dalla classe concreta.
Non contiene logica di gioco: delega tutto al controller.
 
## Persistence — lettura e scrittura dei dati
Gestisce il salvataggio delle partite e il caricamento delle mappe in XML.
Dipende solo dal model per sapere cosa serializzare.
Il controller dipende dalle interfacce `Repository` e `MapRepository`,
non dalle implementazioni XML concrete.
 
## Dipendenze tra i package
 
```
view  ──►  controller  ──►  model  ◄──  persistence
```
 
La freccia indica "dipende da". Il model non dipende da nessuno,
il controller non dipende dalla view né dalla persistence,
la view e la persistence dipendono entrambe solo dal model e dal controller.
 