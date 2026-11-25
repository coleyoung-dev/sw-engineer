Developing and demonstrating SagarVision means working with Android-based AR glasses, a C++ server, and a Windows client at the same time. I brought device connection, APK installation, app launching, and screen checks, which had each needed a separate command-line tool, into one WPF tool.

## Device Connection and App Installation

![SagarVision Manager Android tab](images_videos/sagarvision-manager/android.png)

- Connected AR glasses over ADB by IP, and let a USB-connected device switch to a Wi-Fi connection in one step.
- Built the install list from a configured APK folder and compared it with the versions installed on the device to flag apps that can be updated.

## App Launching and Mirroring

![SagarVision Manager Play tab](images_videos/sagarvision-manager/play.png)

- Let the user pick an app for each target device and start or stop the SagarVision server and AR glasses app from one screen.
- Embedded the scrcpy mirror in the app and recorded through a second, window-less scrcpy client so mirroring keeps running while recording.
- Read logcat in a separate process and delivered entries to the UI in 100 ms batches so a flood of logs does not freeze the interface.
