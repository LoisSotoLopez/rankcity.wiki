# División en compoñentes inicial
## Compoñente de Login
Ten un activity de Login e un fragment de Logeado con Google. Conta cun formulario sinxelo de login e os botóns correspondentes. A maiores, conta cun acceso a un posible formulario de rexistro e unha pantalla axiliar de login con autenticación de Google.

Estado único, cos compoñentes de login.

## Compoñente de Interfaz de Inicio
Está composto por un fragment de Inicio. Ista é a interfaz principal da nosa app, que contén unha mensaxe de benvida e a posibilidade de iniciar unha nova ruta. O seu acceso controlase dende o "main".

Estado único, coa pantalla de benvida. Ten un botón que permite iniciar a actividade de Realización de ruta

## Compoñente de Perfil de Usuario
Está compostado por un fragment de Usuario. Dende esta pantalla poderase ver e editar a información asociada ao usuario logeado, tal como nome de perfil, localización e rutas realizadas (cun filtro temporal). O seu acceso controlase dende o "main".

Estado único, coa información mostrada, que varía dependendo do filtro seleccionado.

## Compoñente de Realización de ruta
Está composto por un activity principal que controla o fragment de Google Maps asociado. Nesta pantalla poderáse ver a ruta que está levando a cabo o usuario no mapa, ademais do tempo e da puntuación desta. Tamén, inclúe un botón de pausa para dar por rematada a ruta que inicia a actividade de Resumo de ruta.

## Compoñente de Resumo de ruta
Está composto por un activity principal. Nesta pantalla vese a información de resumo da ruta levada a cabo, é dicir, o tempo que levou realizar a ruta e a puntuación acadada. Ademais, inclúe un botón para compartir a ruta realizada en redes sociais e outro botón para volver á pantalla de Inicio.

## Compoñente de Leaderboard
Está composto por un fragment de Leaderboard. Pantalla na que o usuario tendrá acceso ao ranking global dos usuarios da aplicación, podendo filtrar por diferentes periodos de tempo. O seu acceso controlase dende o "main". Estado único, coa información mostrada, que varía dependendo do filtro seleccionado.


_Nota: Tanto o fragment de Leaderboard, de Perfil e de Inicio están incluídos nun activity que é considerado o "main", e en todos aparece unha barra de navegación no borde inferior. Existe interconexión entre elas (dende unha calquera, pódese chegar ás demais)._

