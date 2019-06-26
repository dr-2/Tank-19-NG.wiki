**CO8: verificaCollisioneMovimento**\
**OPERAZIONE**: verificaCollisioneMovimento(giocatoreID, newPos).\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**: 
* il Giocatore (autenticato) ha iniziato una partita
* il Giocatore ha inviato il comando muoviCarroAtmato(giocaotoreID, newPosizione) per spostare il Tank nella posizione newPosizione
* è stata creata un'istanza newPos di Posizione


**POST_CONDIZIONI**: 
* è stata creata un'istanza valPos di ValidatorePosizione
* valPos è stato associato con lo stato s della Partita corrente p
* valPos è stato associato con il Tank t mosso dal giocatore
* valPos è stato associato con newPos
* il Tank del giocatore viene spostato in newPos oppure è stata creata un'istanza di Collisione


**CO9: verificaCollisioneSparo**\
**OPERAZIONE**: verificaCollisioneSparo(giocatoreID).\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**:
* il Giocatore (autenticato) ha iniziato una partita
* il Giocatore ha inviato il comando spara(giocatoreID) per sparare con il suo Tank verso la direzione d
* è stata creata un'istanza di Colpo c
* il colpo c è stato associato con la direzione d


**POST_CONDIZIONI**: 
* è stata creata un'istanza valPos di ValidatorePosizione
* valPos è stato associato con lo stato s della Partita corrente p
* valPos è stato associato con il colpo c del Tank t del giocatore
* valPos è stato associato con d
* il colpo del Tank del giocatore viene spostato verso d
* è stata creata un'istanza di Collisione