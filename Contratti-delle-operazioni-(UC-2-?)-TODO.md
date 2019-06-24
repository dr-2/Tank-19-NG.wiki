# Contratti delle operazioni
Sintesi dei contratti delle operazioni
## CO1: preparaPartita
**OPERAZIONE**: preparaPartita(idGiocatore)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: Giocatore autenticato dal sistema\
**POST_CONDIZIONI**: 
* è stata creata una istanza p di Partita
* p è stata associata con il Giocatore
* gli attributi di p sono stati inizializzati
  
  
## CO2: selezionaModalitaGioco
**OPERAZIONE**: selezionaModalitaGioco(idModalita)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: è in corso la preparazione di una partita p\
**POST_CONDIZIONI**: 
* è stata creata una istanza m di Modalita
* m è stata associata con p Partia corrente
* m è stata associata ad una DescrizioneModalita, in base alla corrispondenza con idModalita
* gli attributi di m sono stati inizializzati

## CO3: selezionaLivello
**OPERAZIONE**: selezionaLivello(idLivello)\
**RIFERIMENTI**: User story Preparare una partita, SD Preparare Partita Modalità Classica\
**PRE_CONDIZIONI**: è stata creata una istanza m di Modalita\
**POST_CONDIZIONI**: 
* è stata creata una istanza l di Livello
* l è stata associata con p Partita corrente
* l è stata associata con p Partita corrente
* l è stata associata con una DescrizioneLivello, in base alle corrispondenza con idLivello

