**Tenemos que seguir un orden lineal, para evitar tener pedos en el futuro.**
Esto debería de ser obsoleto, una vez que GitHub Actions decida funcionar :^)
## Explicación
Cualquier modificación en las ramas más inferiores debe subir con una pull request a las ramas superiores cuando haya suficientes cambios a ella, los cuales serán listados junto a su rama a continuación.
He aquí el orden de prioridades, donde la rama superior es la más importante que no se debe modificar hasta que todo esté funcional y verificado, y la rama inferior es donde se hacen pruebas y toda la cosa

***

## Ramas y orden de prioridad
### - main 
  - Rama más importante, **no modificar** a no ser que todo esté comprobado funcional y correcto.
### - app-beta
  - Requisitos para una PR a la rama superior:
    - Revisión del código por al menos dos miembros del equipo.
    - Pruebas automatizadas satisfactorias y pruebas unitarias relevantes (en caso de existir alguna).
    - Documentación completa de las nuevas funciones.
    - Notas claras sobre los cambios que afectan a la experiencia del usuario.
    - No se han detectado errores críticos en la versión actual.
### - app-alpha
  - Rama de pruebas alfa en la que se integran las características y cambios de las primeras fases. 
  - Puede contener funciones experimentales y se utiliza para pruebas iniciales y comentarios.
  - Requisitos para una PR a la rama superior:
    - Revisión del código por al menos un miembro del equipo.
    - Documentación clara de las características en curso.
### - app-prealpha 
  - Rama de pruebas, llena de bugs y cosas incompletas, para el trabajo en curso
  - Aquí es donde si haces un cambio a un archivo, puedes subirlo directamente
  - En esta rama se llevan a cabo el desarrollo y la experimentación iniciales. 
  - Las funciones que se incluyen aquí se encuentran en una fase temprana y pueden estar incompletas.
  - Requisitos para una PR a la rama superior:
    - Revisión del código por el desarrollador y al menos un miembro del equipo.
    - Comentarios claros en el código sobre el desarrollo en curso.
    - Una breve explicación del propósito y los objetivos de los cambios.
    - Debe contener experimentaciones iniciales, aunque sean no funcionales, el chiste es tener la idea para poder trabajarla más a detalle.
### - logos 
  - Para agregar archivos multimedia, en esta rama se deben modificar únicamente cosas dentro de la carpeta assets, organizados por carpetas, como imágenes, logos, videos, etc. 
  - 10 commits o 10 archivos modificados, lo que suceda primero 
  - Esta rama debe hacer pr a la rama superior y a app-playground.


***
## Rama de experimentación
### - app-playground 
  - Rama para jugar y experimentar con herramientas de desarrollo
  - Esta rama no se enlaza con ninguna, pero toma información de 'logos'
  - Esta rama **NO DEBE HACER pr A NINGUNA OTRA RAMA**

***

## Cómo hago una pr?
- Hay que asegurarse que GitHub Desktop se vea así:
<img width="955" alt="GitHub Desktop Fetch Origin" src="https://github.com/Centinela-RR/Custodes/assets/152040336/25b4c5ee-c51d-49b0-979e-16015dc1e66b">

  - En la parte superior de la imagen, se ve que dice Fetch Origin, tiene que verse el botón así. Si dice "pull" o algo, hacerlo, hasta que quede igual que en la imagen.
- Hacer click en Create Pull Request, el botón azul, como se muestra en la imagen a continuación
<img width="955" alt="GitHub Desktop Pull Request" src="https://github.com/Centinela-RR/Custodes/assets/152040336/6be1750f-9c04-443e-8a77-33806cd7ece9">

- Tomando como ejemplo que se hicieron cambios en la rama de "logos" y se quieren subir los cambios a la rama "app-prealpha", se debería ver así
<img width="1363" alt="GitHub able to merge" src="https://github.com/Centinela-RR/Custodes/assets/152040336/0eb8de44-b646-45e3-aba3-a38d24bc5aee">
