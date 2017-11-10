
***

* ##### [[Match|Match]]:
    + _id
    + time
    + duration
    + teams _([{"[[idGun|Objects Estructure#gun]]":"y", "[[idUser|Objects Estructure#user]]" : "z"},{"[[idGun|Objects Estructure#gun]]":"y", "[[idUser|Objects Estructure#user]]" : "z"}])_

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
    + idTransmitter    _(Reference: [[idGun|Objects Estructure#gun]])_
    + idReceiver    _(Reference: [[idGun|Objects Estructure#gun]])_

***
