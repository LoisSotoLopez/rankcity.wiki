Na nosa aplicación temos definidas diferentes corrutinas que vamos a utilizar para facer chamadas á nosa API do Backend.

* Obter datos sobre o perfil do usuario.

* Ao iniciar o percorrido, ir marcando e actualizando as rúas visitadas e a puntuación do usuario (futuro).

* Ao rematar o percorrido, almacenar o recorrido, as rúas e a puntuación final do usuario.

* En principio, usaremos o leaderboard cunha API diferente á do noso backend, polo tanto teremos chamadas a esta API cando queramos mostrar o noso leaderboard.

* No momento de acceder a outro usuario denden o leaderboard, abrisare a pantalla cos datos do usuario e coas rutas/recorridos realizados, polo tanto necesitamos unha chamada ao noso Backend que nos devolva os recorridos de ese usuario.