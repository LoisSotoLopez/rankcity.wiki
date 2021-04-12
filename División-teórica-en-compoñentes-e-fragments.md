# División en compoñentes inicial
## Compoñente de Login
Ten un activity de Login e un fragment de Logeado con Google

## Compoñente de Interfaz de Inicio
Está composto por un fragment de Inicio. Ista é a interfaz principal da nosa app, que contén unha mensaxe de benvida e a posibilidade de iniciar unha nova ruta. O seu acceso controlase dende o "main".

Estado único, coa pantalla de benvida. Ten un botón que permite iniciar a actividade de Realización de ruta

## Compoñente de Perfil de Usuario
Está compostado por un fragment de Usuario. Dende esta pantalla poderase ver e editar a información asociada ao usuario logeado, tal como nome de perfil, localización e rutas realizadas (cun filtro temporal). O seu acceso controlase dende o "main".

Estado único, coa información mostrada, que varía dependendo do filtro seleccionado.

## Compoñente de Realización de ruta
Está composto por un activity principal que controla o fragment de Google Maps asociado.

## Compoñente de Leaderboard
Está composto por un fragment de Leaderboard. Pantalla na que o usuario tendrá acceso ao ranking global dos usuarios da aplicación, podendo filtrar por diferentes periodos de tempo. O seu acceso controlase dende o "main". Estado único, coa información mostrada, que varía dependendo do filtro seleccionado.


_Nota: Tanto o fragment de Leaderboard, de Perfil e de Inicio están incluídos nun activity que é considerado o "main", e en todos aparece unha barra de navegación no borde inferior. Existe interconexión entre elas (dende unha calquera, pódese chegar ás demais)._

