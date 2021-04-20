### Material Design
Temos definida unha paleta de colores iniciais:
<img src="https://raw.githubusercontent.com/LoisSotoLopez/rankcity/main/FotosWiki/paleta.jpg" width="100" height="100"></img>

* Para o botón de inicio do recorrido, a idea é mostrar una animación aumentando o tamaño e mostrando un contraste co fondo principal. A maiores, mostrar unha conta atrás (por exemplo: 3, 2, 1) cargando o mapa en background.
* Animación para o leaderboard mostrando secuencialmente a lista de usuarios do ranking.
* Transición de espera á hora de finalizar o recorrido. ("Finalizando...")
* Botón de "empezar" máis grande, circular, centrado e con letra.
* Botón de finalizar recorrido máis grande e con letra.

### Procesos pesados que aportan lag
* Botón de parar o recorrido. Este botón é o encargado de lanzar a comunicación co Backend e enviar todos os datos do recorrido realizado. A información que se envía pode ser moi grande.
* Leaderboard. Cando se quere mostrar a o ranking de usuarios da app, podemos atopar un pouco de lag xa que necesitamos obter toda a información do Backend.


### Adaptación para o Target da app
A idea inicial é a de realizar un interfaz simple, atractiva e práctica xa que os usuarios necesitan realizar accións sobre a aplicación de manera rápida e intuitiva.

Teremos coma base unha interfaz semellante á da app do Radar Covid do Goberno de España ([Radar Covid](https://play.google.com/store/apps/details?id=es.gob.radarcovid&hl=es&gl=US)), que ten un target semellante ao noso (moi amplio, polo que precisa dun manexo simple e sinxelo).
Entre as características que teremos como base están a dos botóns contrastados e grandes, imaxes sinxelas de axuda ou decoración básica, texto grande e cunha fonte clara, menú inferior con iconas sinxelas e non demasiadas vías de conexión entre pantallas (máis aló das do propio menú integrado).
