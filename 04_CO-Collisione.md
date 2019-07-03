**CO11: muoviProiettili**\
**OPERAZIONE**: eseguiComando().\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**:
* un Giocatore g in possesso di un Tank t richiede il comando fuoco.
**POST_CONDIZIONI**: 
* una istanza c di Comando viene assegnata a t.
* viene invocato t.eseguiComando()
* viene applicata una delle regole di collisione
* lo stato del sistema viene aggiornato