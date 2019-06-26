## **UC08: verificaCollisioneMovimento**
Il Giocatore è autenticato e ha iniziato una partita.\
Il Giocatore vuole spostare il proprio Tank su una nuova posizione.\
Il Sistema verifica se la nuova posizione è occupata da altri oggetti:\
* Se la nuova posizione è occupata da altri oggetti, il Sistema calcola le conseguenze (restare fermi, bonus, malus, ecc.)
* Se la nuova posizione è libera, il Sistema aggiorna la posizione del Tank del giocatore.


## **UC09: verificaCollisioneSparo**
Il Giocatore è autenticato e ha iniziato una partita.\
Il Giocatore vuole sparare un colpo con il proprio Tank (nella direzione in cui il Tank è attualmente orientato).\
Il Sistema verifica se ciascuna nuova posizione, di volta in volta target del colpo, sia occupata da altri oggetti:\
* Se la posizione è occupata da altri oggetti, il Sistema calcola le conseguenze (danno all'altro oggetto, bonus, malus, ecc.)
* Se la posizione è libera, il Sistema aggiorna la posizione del colpo sparato dal Tank del giocatore.