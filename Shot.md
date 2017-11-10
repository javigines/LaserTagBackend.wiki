
* `/api/getShots`
   >(GET)<br>
    Devuelve todos los disparos existentes en la base de datos. [[Shot Estructure|Objects Estructure#shot]].

***

* `/api/getShot` 
   >(GET) [[idEmisor|Objects Estructure#shot]]=(idEmisor del disparo).<br>
    Devuelve un disparo específico. [[Shot Estructure|Objects Estructure#shot]].

***

* `/api/createShot`
   >(POST) [[idEmisor|Objects Estructure#shot]]=(idEmisor del disparo).<br>
    [[idReceptor|Objects Estructure#shot]]=(idReceptor del disparo).<br>
    Crea un nuevo disparo.

***

* `/api/deleteShot`
    >(POST) [[idEmisor|Objects Estructure#user]]=(idEmisor del disparo).<br>
    Borra el disparo especificado.

***

* `/api/deleteAllShot`
    >(GET)
    Borra todos los disparos de la base de datos.

***
