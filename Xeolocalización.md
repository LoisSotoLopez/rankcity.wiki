### Permisos
Na nosa aplicación necesitamos pedir permisos de acceso á ubicación do dispositivo ao usuario.

### Xeolocalización
Necesitamos obter a localización actual do usuario.

### Visualización dos mapas
Amosaremos un mapa dinámico coa ubicación actual do usuario.

Para facer todo isto, seguimos o seguinte proceso:
* Sobrescribimos o método **onStart()** da nosa _MapsActivity_. Se temos permisos podemos chamar ao método **getLocation()** para obter a ubicación actual do usuario, en caso contrario, lanzaremos o método **_requestPermissions()_** para solicitar os permisos.