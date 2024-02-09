Esto es más que nada para poder realizar pruebas locales sin escribir ni tratar directo con la db que está en la nube, útil para no consumir recursos innecesariamente.

## Pasos!
1. Descargar el **Firebase CLI**: https://firebase.tools/bin/win/instant/latest
2. Abre el binario para abrir una línea de comandos en donde puedes correr el comando de `firebase`
3. Inicia sesión en Firebase utilizando tu cuenta de Google que cuenta con acceso al proyecto ejecutando el siguiente comando:

```
firebase login
```

> - Este comando conecta tu máquina local a Firebase y te da acceso al proyecto
> - Nota: El comando `firebase login` abre una página web que se conecta a localhost en tu máquina.

4. Comprueba que la CLI está correctamente instalada y que accede a tu cuenta listando el proyecto Firebase. Ejecute el siguiente comando:

```
firebase projects:list
```

> - Deberías de poder ver `custodes`

5. Descarga y descomprime [firebase-emu.zip](https://github.com/Centinela-RR/Custodes/files/14220497/firebase-emu.zip)

6. Cierra el CLI y muévelo a la carpeta que descomprimiste donde están los archivos (`firebase-emu`)

7. Abre el CLI nuevamente, una vez que esté dentro de la carpeta `firebase-emu` y ejecuta el siguiente comando:
`firebase emulators:start`

8. Cuando termines de hacer pruebas, haz Ctrl+C para cerrarlo tranquilamente y asegurarse que no haya corrupción en los archivos