# Contratti delle operazioni
Sintesi dei contratti delle operazioni

## CO3: creaPartita
**OPERAZIONE**: creaPrtita(idGiocatore)\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato \
**POST_CONDIZIONI**: Viene creata un istanza di Partita p e viene messa in stato CERCA_GIOCATORI. Viene comunicato al Giocatore l'ID della Partita p. Viene creata una istanza t di OggettoDiGioco tank e viene assegnata al giocatore g

## CO5: preparaPartita
**OPERAZIONE**: preparaPartita(idGiocatore)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: Giocatore autenticato dal sistema\
**POST_CONDIZIONI**: 
* è stata creata una istanza p di Partita
* p è stata associata con il Giocatore
* gli attributi di p sono stati inizializzati
  
  
## CO6: selezionaModalitaGioco
**OPERAZIONE**: selezionaModalitaGioco(idModalita)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: è in corso la preparazione di una partita p\
**POST_CONDIZIONI**: 
* è stata creata una istanza m di Modalita
* m è stata associata con p Partia corrente
* m è stata associata ad una DescrizioneModalita, in base alla corrispondenza con idModalita
* gli attributi di m sono stati inizializzati

## CO7: selezionaLivello
**OPERAZIONE**: selezionaLivello(idLivello)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: è stata creata una istanza m di Modalita\
**POST_CONDIZIONI**: 
* è stata creata una istanza l di Livello
* l è stata associata con p Partita corrente
* l è stata associata con p Partita corrente
* l è stata associata con una DescrizioneLivello, in base alle corrispondenza con idLivello

