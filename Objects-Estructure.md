
***

* ##### [[Match|Match]]:
    + _id
    + time
    + duration
    + teams _([{"idGun":"y", "idUser" : "z"},{"idGun":"y", "idUser" : "z"}])_

***

* ##### [[User|User]]:
    + _id
    + nickname
    + lp
    + points

***

* ##### [[Gun|Gun]]:
    + (#idGun) idGun
    + damage

***

* ##### [[Shot|Shot]]:
    + idTransmitter    _(Reference: idGun)_
    + idReceiver    _(Reference: idGun)_

***
