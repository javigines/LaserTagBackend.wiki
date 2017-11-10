# Match


* `/api/getMatchs`
   >(GET)<br>
    Devuelve todos los matchs existentes en la base de datos. [[Match Estructure|Objects Estructure]].

***

* `/api/getMatch` 
   >(GET) idMatch=(Id del partido requerido).<br>
    Devuelve un match específico. [[Match Estructure|Objects Estructure]].

***

* `/api/createMath`
   >(POST) JSON<br>
    x = Duración del partido.<br>
    y = Id pistola usada.<br>
    z = Id usuario.<br>
    t = Vida de los usuarios en la partida.

        "time" : "x",
        "teams" : [{"idGun":"y", "idUser" : "z"},
                   {"idGun":"y", "idUser" : "z"},
                   {"idGun":"y", "idUser" : "z"}],
        "life": t<br>
    > Crea un nuevo partido. Devuelve el tiempo de comienzo de partido.

***

* `/api/deleteMatch`
    >(POST) idMatch=(Id del partido requerido).<br>
    Borra el partido especificado.

***

* `/api/deleteAllMatch`
    >(GET)
    Borra todos los partidos de la base de datos.

***
