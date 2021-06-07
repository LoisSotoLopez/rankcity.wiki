### Material Design
Temos definida unha paleta de colores iniciais:
<img src="https://raw.githubusercontent.com/LoisSotoLopez/rankcity/main/FotosWiki/paleta.jpg" width="100" height="100"></img>

* Para o botón de inicio do recorrido, a idea é mostrar una animación aumentando o tamaño e mostrando un contraste co fondo principal. A maiores, mostrar unha conta atrás (por exemplo: 3, 2, 1) cargando o mapa en background.
* Animación para o leaderboard mostrando secuencialmente a lista de usuarios do ranking.
* Transición de espera á hora de finalizar o recorrido. ("Finalizando...")
* Botón de "empezar" máis grande, circular, centrado e con letra.
* Botón de finalizar recorrido grande e con icono.
* Botón para incluír foto de perfil con icono de cámara para que sea máis sinxelo de identificar.

### Procesos pesados que aportan lag
* Botón de parar o recorrido. Este botón é o encargado de lanzar a comunicación co Backend e enviar todos os datos do recorrido realizado. A información que se envía pode ser moi grande.
* Leaderboard. Cando se quere mostrar a o ranking de usuarios da app, podemos atopar un pouco de lag xa que necesitamos obter toda a información do Backend.


### Adaptación para o Target da app
A idea inicial é a de realizar un interfaz simple, atractiva e práctica xa que os usuarios necesitan realizar accións sobre a aplicación de manera rápida e intuitiva.

Teremos coma base unha interfaz semellante á da app do Radar Covid do Goberno de España ([Radar Covid](https://play.google.com/store/apps/details?id=es.gob.radarcovid&hl=es&gl=US)), que ten un target semellante ao noso (moi amplio, polo que precisa dun manexo simple e sinxelo).
Entre as características que teremos como base están a dos botóns contrastados e grandes, imaxes sinxelas de axuda ou decoración básica, texto grande e cunha fonte clara, menú inferior con iconas sinxelas e non demasiadas vías de conexión entre pantallas (máis aló das do propio menú integrado).

Nas primeiras versións estables da aplicación, esta requerirá dun certo tempo de uso para comezar a xerar información interesante para o usuario. Proporcionar esta información é o principal atractivo da aplicación. Para asegurar que o usuario atope atractivo o uso de RankCity mentres non se poida xerar esa información de interese, consideramos o uso de reforzos positivos en dous puntos do fluxo de uso da aplicación: antes e despois de comezar a rexistrar a _ruta_ .

O botón que permite ao usuario comezar a ruta será grande, ocupará un gran espazo na pantaia e estará animado. Consideramos a animación deste botón como unha conta atrás, de xeito que por unha parte se cree expectación no usuario e se poida ir realizando o procesamento necesario para cargar o mapa. Deste xeito o efecto daríase unha maior sensación de fluidez, e por tanto evítase o rechazo por parte do usuario, que se se tivese que esperar a cargar o mapa. 

Unha vez rematada a _ruta_, consideramos animar unha mensaxe de noraboa acompañada pola puntuación obtida durante a actividade. Esto serviría como reforzo positivo para fomentar o retorno do usuario á aplicación.