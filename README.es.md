# Qareeb | قريب

[العربية](README.md) · [English](README.en.md) · **Español**

Qareeb te avisa cuando llegas a un lugar o pasas cerca. Elige un punto en el mapa, escribe tu mensaje y decide a qué distancia quieres recibir el aviso.

[Descargar Qareeb 2.3 para Android](Qareeb-2.3.apk?raw=true) · Android 13 o posterior · Árabe, inglés y español

## Cómo crear un recordatorio

1. Permite las notificaciones y activa la ubicación precisa. Para recibir avisos en segundo plano, selecciona **Permitir siempre** en los permisos de ubicación.
2. Busca un lugar, pega sus coordenadas o toca un punto en el mapa. Elige una distancia de entre 150 m y 5 km.
3. Selecciona **Una vez** o **Cada visita** y pulsa **Guardar recordatorio**. Pulsa **Probar aviso** para escuchar el tono Regreso.
4. Si vas a pasar en coche por el lugar, activa **Conducción** antes de salir y desactiva este modo al llegar. Consume más batería. Si atraviesas la zona rápidamente, el aviso podría llegar tarde o no llegar.

## Cómo compilar la aplicación

Descarga y descomprime el [código fuente](Qareeb-2.3-Source.zip?raw=true). Abre la carpeta `Qareeb` en Android Studio con JDK 17, Android SDK 35 y Gradle 8.9 instalado localmente. Ejecuta este comando desde la raíz del proyecto para generar un APK de depuración.

```sh
gradle :app:assembleDebug
```

El nombre del paquete es `om.qareeb.places`. Para actualizar una instalación existente, firma el nuevo APK con la clave de firma original. Guarda esa clave fuera del repositorio.

## Datos y servicios

Los recordatorios se guardan en tu dispositivo. La búsqueda utiliza Android Geocoder y Photon. Qareeb envía a Photon las coordenadas del centro del mapa para dar prioridad a los resultados cercanos. Los mapas se cargan por Internet desde OpenStreetMap y Esri World Imagery. La opción de Google Maps abre una búsqueda externa.

La aplicación incluye Leaflet y la fuente Readex Pro. Ambas licencias están en `app/src/main/assets`.

Hecho con amor en Omán 💜
