# Qareeb | قريب

[العربية](README.md) · **English** · [Español](README.es.md)

Qareeb reminds you when you arrive at a place or pass nearby. Pick a spot on the map, write your message, and choose how close you want to be when the alert appears.

[Download Qareeb 2.3 for Android](Qareeb-2.3.apk?raw=true) · Android 13 or later · Arabic, English and Spanish

## Set a reminder

1. Allow notifications and precise location. To receive alerts in the background, set location access to **Allow all the time**.
2. Search for a place, paste its coordinates, or tap the map. Choose an alert distance from 150 m to 5 km.
3. Select **Once** or **Every visit**, then tap **Save reminder**. Tap **Test alert** to hear the Homecoming chime.
4. If you plan to drive past the place, turn on **Drive mode** before you leave and turn it off when you arrive. This mode uses more battery. Alerts may arrive late or be missed if you pass through the area quickly.

## Build the app

Download and extract the [source code](Qareeb-2.3-Source.zip?raw=true). Open the `Qareeb` folder in Android Studio with JDK 17, Android SDK 35 and a local installation of Gradle 8.9. Run this command from the project root to build a debug APK.

```sh
gradle :app:assembleDebug
```

The package name is `om.qareeb.places`. To update an existing installation, sign the new APK with the original signing key. Keep that key outside the repository.

## Data and services

Reminders stay on your device. Search uses Android Geocoder and Photon. Qareeb sends the map center to Photon to prioritize nearby results. Map tiles load online from OpenStreetMap and Esri World Imagery. The Google Maps option opens an external search.

The app includes Leaflet and the Readex Pro font. Both licenses are in `app/src/main/assets`.

Made with love in Oman 💜
