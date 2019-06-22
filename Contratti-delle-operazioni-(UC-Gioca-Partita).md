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
**PRE_CONDIZIONI**: Giocatore autenticato e connesso ad una partita in svolgimento\
**POST_CONDIZIONI**: Viene inviato un messaggio di comando m al sistema
  
