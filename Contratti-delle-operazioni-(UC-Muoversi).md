# Contratti delle operazioni
Sintesi dei contratti delle operazioni
## CO1: inviaComando
**OPERAZIONE**: inviaComando(comando)\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato e connesso ad una partita\
**POST_CONDIZIONI**: Il carro armato controllato dal giocatore viene mosso dal sistema

## CO2: inviaAggiornamentoStato
**OPERAZIONE**: inviaAggiornamentoStato(stato)\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato e connesso ad una partita. Partita in svolgimento\
**POST_CONDIZIONI**: Il giocatore riceve l'aggiornamento di stato e lo visualizza appena possibile

## CO3: creaPartita
**OPERAZIONE**: creaPrtita()\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore autenticato \
**POST_CONDIZIONI**: Viene creata un istanza di Partita p e viene messa in stato CERCA_GIOCATORI. Viene comunicato al Giocatore l'ID della Partita p. Viene creata una istanza t di OggettoDiGioco tank e viene assegnata al giocatore g
  
## CO4: connettiPartita
**OPERAZIONE**: connettiPartita(idPartita)\
**RIFERIMENTI**: User story Gioca partita\
**PRE_CONDIZIONI**: Giocatore g è autenticato, Partita p è stata creata, il Tank t di g è stato istanziato e assegnato al giocatore p\
**POST_CONDIZIONI**: Il giocatore g ha accesso agli aggiornamenti di stato inviati dal sistema sulla Partita p