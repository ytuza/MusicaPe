# MusicaPe

Proyecto Android en Java que explora las recomendaciones de Spotify a partir de artistas y canciones. La aplicación busca por nombre, toma el primer resultado y usa los elementos seleccionados para solicitar sugerencias.

![Pantalla de búsqueda y recomendaciones en MusicaPe](musicapeIma.png)

## Cómo revisar el proyecto

1. Abre el repositorio en Android Studio. El [archivo de configuración](app/build.gradle) registra el SDK de compilación 30 y un SDK mínimo de 24.
2. En [MainActivity.java](app/src/main/java/com/example/musicape/MainActivity.java) puedes seguir cómo se realizan las búsquedas y se construye la consulta de recomendaciones.
3. Para probar una integración autorizada en una copia local, la versión original lee un token de acceso temporal del recurso `token` en `app/src/main/res/values/strings.xml`. Mantén el valor solo en tu copia local.

Spotify restringe el acceso al endpoint de recomendaciones que usa la app. Para ejecutar el flujo completo se necesita una integración con acceso a ese endpoint. [Referencia de Spotify](https://developer.spotify.com/business/documentation/web-api/reference/get-recommendations)
