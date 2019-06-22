# Contratti delle operazioni
Sintesi dei contratti delle operazioni
## CO1: inviaComando
**OPERAZIONE**: inviaComando()\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato e connesso ad una partita\
**POST_CONDIZIONI**: Il carro armato controllato dal giocatore viene mosso dal sistema

## CO2: inviaAggiornamentoStato
**OPERAZIONE**: inviaAggiornamentoStato()\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato e connesso ad una partita. Partita in svolgimento\
**POST_CONDIZIONI**: Il giocatore riceve l'aggiornamento di stato e lo visualizza appena possibile

## CO3: giocaPartita
**OPERAZIONE**: giocaPArtita()\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato \
**POST_CONDIZIONI**: Viene cercata una Partita p in stato CERCA_GIOCATORI. Se non esiste viene creata un istanza di Partita p e viene messa in stato CERCA_GIOCATORI. Viene comunicato al Giocatore l'ID della Partita p
  
