
* `/api/getGuns`
   >(GET)<br>
    Devuelve todas los armas existentes en la base de datos. [[Gun Estructure|Objects Estructure#gun]].

***

* `/api/getGun` 
   >(GET) [[idGun|Objects Estructure#user]]=(idGun del arma).<br>
    Devuelve un arma específico. [[Gun Estructure|Objects Estructure#gun]].

***

* `/api/createGun`
   >(POST) [[idGun|Objects Estructure#gun]]=(idGun del arma).<br>
    [[damage|Objects Estructure#gun]]=(Daño del arma).<br>
    Crea una nueva arma.

***

* `/api/deleteGun`
    >(POST) [[idGun|Objects Estructure#gun]]=(idGun del arma).<br>
    Borra el arma especificada.

***

* `/api/deleteAllGun`
    >(GET)
    Borra todas las armas de la base de datos.

***
