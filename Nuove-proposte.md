# Nuove proposte

_**Disclaimer**_ Scusate se creo una nuova pagina, ma temo che inserendo nuovi elementi nella lista rischieremmo soltanto di perderceli (a parte che la pagina _Requisiti_ mi sembra un po' outdated).

## Miglioramenti principali
**Fare pubblicità alla pagina booking**
Penso che questo progetto stia venendo davvero bene ed è un peccato che la gente lo conosca e lo usi così poco.

### Prenotazione aule
Secondo me il principale miglioramento sarebbe quello che ho spiegato a voce sia a Daniele che a Federico. Ho un'idea abbastanza precisa di come dovrebbe essere la pagina per aggiungere eventi, che se volete posso spiegarvi per bene una sera. Comunque, grossomodo l'idea sarebbe:
- per ogni attività, quattro campi in una stessa finestra: aula, ora inizio, ora fine, calendario
- cambiando aula e orario cambiano i giorni selezionabili sul calendario, in accordo con le disponibilità
- si possono selezionare più giorni dallo stesso calendario
- un apposito pulsante "Aggiungi" permette di creare eventi per l'aula selezionata, all'orario selezionato, nei giorni scelti
- sotto i quattro campi summenzionati, il riepilogo di tutte gli eventi, con un pulsante per rimuoverli
- (extra) passando il mouse sui giorni del calendario compare una finestrella che mostra in quali orari del giorno sono prenotati

_Commento di Daniele:_ questa parte potremmo metterla in cima sopra la lista degli eventi lasciandola che è ora (mettendo eventi extra mostrati alla fine di default a zero). Per funzionare serve JavaScript pesante quindi la metterei hidden e viene mostrata solo se JavaScript è attivo. Jquery datepicker dovrebbe supportare la selezione multipla, al pressione di aggiungi salverei anche in automatico.

## Aggiustamenti minori
- [ ] "Approvato" di default
- [ ] modificare il model con gli attributi delle attività in: classe, nome, professore/i, descrizione
- [X] allargare il campo descrizione: dal mio punto di vista questo campo potrebbe servire per inserire il programma del corso, quindi sarebbe buona cosa fosse abbastanza grande da contenerlo (= farlo diventare un campo text nel model)
- [ ] ordinare le aule per edificio
- [ ] nella pagina di ciascuna aula aggiungere una mappa di Google con la posizione (fattibile con Google maps e JavaScript)

## Aggiustamenti _davvero poco_ importanti
- [X] poter scrivere in markdown nella casella della descrizione del corso. DONE
- [ ] poter scrivere in markdown il testo degli avvisi (limitato a bold e italic)
- [ ] feed rss per ogni corso, di modo che gli utenti possano ricevere avvisi per corsi specifici nei giorni in cui ci sono i corsi, con orari e aula

## Aggiustamenti richiesti dalla segreteria
- [ ] Poter restringere l'orario in cui si può prenotare un'aula in base al giorno della settimana