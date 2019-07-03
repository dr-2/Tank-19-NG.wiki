**CO8: verificaCollisioneMovimento**\
**OPERAZIONE**: isColliding(OggettoDiGioco oggettoCheSiMuove).\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**: 
* Un istanza p di Partita è in corso
* Un OggettoDiGioco o deve muoversi in una delle direzioni

**POST_CONDIZIONI**: 

**CO9: applicaCollisione**\
**OPERAZIONE**: applicaCollisione().\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**:
* isColliding è stato invocato ed ha restituito true
**POST_CONDIZIONI**: 
* è stata creata un istanza r di RegolaCollisione
* viene applicata la regola r, invocando il metodo r.applicaEffetto(oggettoMosso, oggettoCheSubisceCollisione)

**CO10: fuoco**\
**OPERAZIONE**: eseguiComando().\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**:
* un Giocatore g in possesso di un Tank t richiede il comando fuoco.
**POST_CONDIZIONI**: 
* una istanza c di Comando viene assegnata a t.
* viene invocato t.eseguiComando()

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

