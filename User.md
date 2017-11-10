
* `/api/getUsers`
   >(GET)<br>
    Devuelve todos los users existentes en la base de datos. [[Users Estructure|Objects Estructure#user]].

***

* `/api/getUser` 
   >(GET) [[nickname|Objects Estructure#user]]=(Nickname del jugador).<br>
    Devuelve un user específico. [[User Estructure|Objects Estructure#user]].

***

* `/api/createUser`
   >(POST) [[nickname|Objects Estructure#user]]=(Nickname del jugador).<br>
    Crea un nuevo jugador.

***

* `/api/deleteUser`
    >(POST) [[nickname|Objects Estructure#user]]=(Nickname del jugador).<br>
    Borra el user especificado.

***

* `/api/deleteAllUser`
    >(GET)
    Borra todos los users de la base de datos.

***
