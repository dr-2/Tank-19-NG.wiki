**CO8: Collisione da movimento**\
**OPERAZIONE**: verificaCollisioneMovimento(comando).\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**: Il Giocatore (autenticato) ha iniziato una partita e ha inviato il comando muoviCarroAtmato() per spostare il Tank nella posizione newPos.\
**POST_CONDIZIONI**: 
* è stata creata un'istanza valPos di ValidatorePosizione
* valPos è stato associato con lo stato s della Partita corrente p
* valPos è stato associato con il Tank t mosso dal giocatore
* valPos è stato associato con newPos
* il Tank del giocatore viene spostato in newPos oppure è stata creata un'istanza di Collisione

**CO9: Collisione da sparo**\
**OPERAZIONE**: verificaCollisioneSparo(comando).\
**RIFERIMENTI**: User story Gioca Partita.\
**PRE_CONDIZIONI**: Il Giocatore (autenticato) ha iniziato una partita e ha inviato il comando spara() per sparare con il suo Tank verso la direzione d.\
**POST_CONDIZIONI**: 
* è stata creata un'istanza valPos di ValidatorePosizione
* valPos è stato associato con lo stato s della Partita corrente p
* valPos è stato associato con il colpo c del Tank t del giocatore
* valPos è stato associato con d
* il colpo del Tank del giocatore viene spostato verso d
* è stata creata un'istanza di Collisione