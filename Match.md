
* `/api/getMatchs`
   >(GET)<br>
    Devuelve todos los matchs existentes en la base de datos. [[Match Estructure|Objects Estructure#match]].

***

* `/api/getMatch` 
   >(GET) [[idMatch|Objects Estructure#match]]=(Id del partido requerido).<br>
    Devuelve un match específico. [[Match Estructure|Objects Estructure#match]].

***

* `/api/createMath`
   >(POST) JSON<br>
    x = Duración del partido.<br>
    y = Id pistola usada.<br>
    z = Id usuario.<br>
    t = Vida de los usuarios en la partida.

        "time" : "x",
        "teams" : [{"[[idGun|Objects Estructure#gun]]":"y", "[[idUser|Objects Estructure#user]]" : "z"},
                   {"[[idGun|Objects Estructure#gun]]":"y", "[[idUser|Objects Estructure#user]]" : "z"},
                   {"[[idGun|Objects Estructure#gun]]":"y", "[[idUser|Objects Estructure#user]]" : "z"}],
        "life": t<br>
    > Crea un nuevo partido. Devuelve el tiempo de comienzo de partido.

***

* `/api/deleteMatch`
    >(POST) [[idMatch|Objects Estructure#match]]=(Id del partido requerido).<br>
    Borra el partido especificado.

***

* `/api/deleteAllMatch`
    >(GET)
    Borra todos los partidos de la base de datos.

***
