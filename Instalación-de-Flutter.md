Te animaste (o te obligaron) a trabajar en código? Sad, pero hey, te hice instrucciones para esto, y que no puedas flojear a gusto!:D

## Empecemos!

0. Instala `Visual Studio Code`
1. Visita los documentos oficiales: https://docs.flutter.dev/get-started/install
2. Sigue estos pasos por que sé que te dará flojera y/o te es más conveniente leer esta página en español
3. (Opcional) Instala `Android Studio 2022.3` (mínimo), descargado de aquí: https://developer.android.com/studio

Para instalar Android Studio en Windows, sigue estos pasos:
- Haz doble clic en el .exe (recomendado) para iniciarlo.
- Sigue el asistente de configuración de Android Studio e instala los paquetes SDK recomendados.

4. Instala `GitHub Desktop` siguiendo los pasos de aquí: https://github.com/Centinela-RR/Custodes/wiki/Instrucciones-para-GitHub-Desktop
5. Abre el repositorio (`Custodes`) en Visual Studio Code
6. Instala la extensión de `Flutter` y `Better Comments`
7. Cuando aparezca el cuadro de diálogo `Select Folder for Flutter SDK`, elige dónde quieres instalar Flutter.

- VS Code te pone en tu perfil de usuario para empezar.
- Considera tu perfil de usuario o C:\dev.

****
### Advertencia:
No instales Flutter en un directorio o ruta que cumpla una o ambas de las siguientes condiciones:

- La ruta contiene caracteres especiales o espacios.
- La ruta requiere privilegios elevados.
Por ejemplo, C:Archivos de programa no cumple ambas condiciones.
****
8. Haz clic en `Clone Flutter`.

- Mientras se descarga Flutter, VS Code muestra esta notificación emergente:

```
Downloading the Flutter SDK. This may take a few minutes.
```

Esta descarga tarda unos minutos. Si crees que la descarga se ha detenido, haz clic en Cancelar y vuelve a iniciar la instalación.

- Una vez finalizada la descarga de Flutter, aparecerá el panel de salida.

```
Checking Dart SDK version...
Downloading Dart SDK from the Flutter engine ...
Expanding downloaded archive...
```

- Cuando se descargue correctamente, VS Code muestra esta notificación emergente:

```
Initializing the Flutter SDK. This may take a few minutes.
```


- Cuando la instalación de Flutter se realiza correctamente, VS Code muestra esta notificación emergente:

```
Do you want to add the Flutter SDK to PATH so it's accessible
in external terminals?
```
9. Haz clic en `Add SDK to PATH`.
Cuando se realiza correctamente, aparece una notificación:

```
The Flutter SDK was added to your PATH
```

- VS Code puede mostrar un aviso de Google Analytics.

10. Haz clic en no aceptar, negar o lo que sea
11. Para poder trabajar en Android Studio, sigue las instrucciones de [aquí](https://docs.flutter.dev/get-started/install/windows/mobile#configure-android-development)