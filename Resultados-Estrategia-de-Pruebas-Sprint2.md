# Resultados obtenidos en el Sprint 2 de la implementación de pruebas planteada en la [Estrategia de Pruebas](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Estrategia-de-Pruebas2)

## Evidencias de las pruebas manuales
https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EpYqKYbvahVPjY5UzP53BIUB_BQS-eUkvvU_uISOPb39CA?e=xbByfi

***

## Reporte del perfilamiento de la app
https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Perfilamiento
<br> <br>
Tras realizar el reporte de perfilamiento de la aplicación Vinilos, es posible concluir que las [micro-optimizaciones](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Micro-Optimizaciones) realizadas en cuanto a corrutinas, inclusión de librerías para caching de imágenes, ajustes de código en kotling y linting, y modificaciones de mejoramiento de GPU desarrollan un papel importante en la construcción y mejoramiento de desempeño de la aplicación puesto que reduce exceso de recursos permitiendo una ejecución fiable, eficiente y amena de la misma.

***

### [HU04 Consultar la información detallada de un álbum](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU04)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de detalle de álbum, verificar su visualización.
2. Verificar que detalle de álbum contenga el título del álbum
3. Verificar que detalle de álbum contenga una portada

##### Evidencias:

Escenario 1: <br>
<img width="562" alt="Screen Shot 2022-11-19 at 6 29 15 PM" src="https://user-images.githubusercontent.com/16799843/202875604-85b7908d-3926-487d-b0c4-1bca1564c5a9.png">
<br>
Emulador: <br>
<img width="236" alt="Screen Shot 2022-11-19 at 5 18 50 PM" src="https://user-images.githubusercontent.com/16799843/202873580-ef0a9a79-a8d7-456f-8d2b-33764bc39e22.png">
<br><br>
Escenario 2: <br>
<img width="561" alt="Screen Shot 2022-11-19 at 6 32 08 PM" src="https://user-images.githubusercontent.com/16799843/202875677-47a5bb00-9ea5-4f51-8077-bd748959da59.png">
<br>
Emulador: <br>
<img width="244" alt="Screen Shot 2022-11-19 at 5 15 40 PM" src="https://user-images.githubusercontent.com/16799843/202873476-a5f527f6-5b86-4490-b7c8-bd247f6b23bb.png">


#### Pruebas manuales
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista 
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes

##### * Android 10 (Quince tart): [Evidencia aquí](https://uniandes-my.sharepoint.com/:v:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10/[HU04.mp4](https://uniandes-my.sharepoint.com/:v:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10/HU04.mp4?csf=1&web=1&e=8f2dQa)?csf=1&web=1&e=8f2dQa)
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum **(Exitoso)**
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes **(Exitoso)**

##### * Android 12 (Snow cone): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/Essr0vf79IdKpXEAwFD3m8EBYVoBaXZ_9BVX8cXk_Sj7Ww?e=zWh6hN)
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum **(Exitoso)**
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes **(Exitoso)**

##### * Android 11 (Red velvet cake): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EovCIOAVQEFOpLcqqQmNOvoBaGUI_UAOn30pMDm9QI-FTA?e=RK9h6N)
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum **(Exitoso)**
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes **(Exitoso)**


##### * Emulador Android 5 (Lollipop): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EmwKeU7H3gVJjTdAapFeqBkBDN2dT1g-kJ7qt8chvoAJfQ?e=85fbZE)
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum **(Exitoso)**
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes **(Exitoso)**

***

### [HU05 Consultar listado de artistas](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU05)

#### Pruebas automatizadas con Espresso (Apis de automatización)


##### Evidencias:

Escenario 1: <br>
<img width="565" alt="Screen Shot 2022-11-19 at 5 30 43 PM" src="https://user-images.githubusercontent.com/16799843/202874058-77de3a77-fb04-4bc9-b9de-ee07019d8cb0.png">
<br>
Emulador: <br>
<img width="236" alt="Screen Shot 2022-11-19 at 5 18 50 PM" src="https://user-images.githubusercontent.com/16799843/202873580-ef0a9a79-a8d7-456f-8d2b-33764bc39e22.png">
<br><br>
Escenario 2: <br>
<img width="562" alt="Screen Shot 2022-11-19 at 5 16 39 PM" src="https://user-images.githubusercontent.com/16799843/202873511-2dab206f-90db-4499-9b69-8d27da9af00a.png">
<br>
Emulador: <br>
<img width="244" alt="Screen Shot 2022-11-19 at 5 15 40 PM" src="https://user-images.githubusercontent.com/16799843/202873476-a5f527f6-5b86-4490-b7c8-bd247f6b23bb.png">



#### Pruebas manuales
1. Verificación del ordenamiento de la lista, dependiendo de la creación del artista para validar.
2. Verificar que existan los ítems de la lista y sus detalles 
3. Verificar que se muestre la imagen de portada en un ítem

##### * Android 12 (Snow cone): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/Essr0vf79IdKpXEAwFD3m8EBYVoBaXZ_9BVX8cXk_Sj7Ww?e=zWh6hN)
1. Verificación del ordenamiento de la lista, por nombre en orden descendente. **(Exitoso)**
2. Verificar que existan los ítems de la lista y sus detalles **(Exitoso)**
3. Verificar que se muestre la imagen de portada en un ítem **(Exitoso)**

##### * Android 11 (Red velvet cake): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EpBT6yssuxxDhhzhoN9pM3UBQvooqIZ-AYXGVkA69pMCwg?e=wXYUE3)
1. Verificación del ordenamiento de la lista, por nombre en orden descendente. **(Exitoso)**
2. Verificar que existan los ítems de la lista y sus detalles **(Exitoso)**
3. Verificar que se muestre la imagen de portada en un ítem **(Exitoso)**

##### * Android 10 (Quince tart): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/[Android-10](https://uniandes-my.sharepoint.com/:f:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10?csf=1&web=1&e=dfb8Ax)?csf=1&web=1&e=dfb8Ax)
1. Verificación del ordenamiento de la lista, por nombre en orden descendente. **(Exitoso)**
2. Verificar que existan los ítems de la lista y sus detalles **(Exitoso)**
3. Verificar que se muestre la imagen de portada en un ítem **(Exitoso)**

##### * Emulador Android 5 (Lollipop): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/Er37AmVpJelHg6hzvFdaRo4B96PHlG6RwCVhs_ALZpCmmg?e=WichE4)
1. Verificación del ordenamiento de la lista, por nombre en orden descendente. **(Exitoso)**
2. Verificar que existan los ítems de la lista y sus detalles **(Exitoso)**
3. Verificar que se muestre la imagen de portada en un ítem **(Exitoso)**

***

### [HU06 Consultar la información detallada de un artista](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU06)

#### Pruebas automatizadas con Espresso (Apis de automatización)

1. Navegación hasta la vista de detalle de artista, verificar su visualización.
2. Verificar que detalle del artista contenga el nombre del artista
3. Verificar que detalle del artista contenga una portada 

##### Evidencias:

Escenario 1: <br>
<img width="564" alt="Screen Shot 2022-11-19 at 7 15 59 PM" src="https://user-images.githubusercontent.com/16799843/202876685-cd044bf5-5c40-4ca7-b0a8-9762c44cbb96.png">
<br>
Emulador: <br>
<img width="236" alt="Screen Shot 2022-11-19 at 5 18 50 PM" src="https://user-images.githubusercontent.com/16799843/202873580-ef0a9a79-a8d7-456f-8d2b-33764bc39e22.png">
<br><br>
Escenario 2: <br>
<img width="560" alt="Screen Shot 2022-11-19 at 7 00 12 PM" src="https://user-images.githubusercontent.com/16799843/202876446-af8d7c10-d93f-44b3-965d-eebc5072b094.png">
<br>
Emulador: <br>
<img width="244" alt="Screen Shot 2022-11-19 at 5 15 40 PM" src="https://user-images.githubusercontent.com/16799843/202873476-a5f527f6-5b86-4490-b7c8-bd247f6b23bb.png">



#### Pruebas manuales
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista 
2. Verificar que se visualice el nombre del artista y su descripción
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas

##### * Android 12 (Snow cone): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/Essr0vf79IdKpXEAwFD3m8EBYVoBaXZ_9BVX8cXk_Sj7Ww?e=zWh6hN)
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del artista y su descripción **(Exitoso)**
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas **(Exitoso)**

##### * Android 11 (Red velvet cake): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EqJyE7Il_HZKhO9pf3z4anEBkgkshQedOrBtauFfM-m2Eg?e=acd1Xl)
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del artista y su descripción **(Exitoso)**
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas **(Exitoso)**

##### * Android 10 (Quince tart): [Evidencia aquí](https://uniandes-my.sharepoint.com/:f:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/[Android-10](https://uniandes-my.sharepoint.com/:f:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10?csf=1&web=1&e=3RhG8h)?csf=1&web=1&e=3RhG8h)
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del artista y su descripción **(Exitoso)**
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas **(Exitoso)**


##### * Emulador Android 5 (Lollipop): [Evidencia aquí](https://uniandes-my.sharepoint.com/:v:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10/[HU06.mp4](https://uniandes-my.sharepoint.com/:v:/r/personal/lc_lopezs12_uniandes_edu_co/Documents/Moviles-Sprint1-Evidencia-Pruebas/Sprint2/Android-10/HU06.mp4?csf=1&web=1&e=UE4ufP)?csf=1&web=1&e=UE4ufP)
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista **(Exitoso)**
2. Verificar que se visualice el nombre del artista y su descripción **(Exitoso)**
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una **(Exitoso)**
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas **(Exitoso)**


> **_NOTA:_** Los vídeos de evidencia de las pruebas manuales se dejan en una carpeta compartida debido a las limitaciones de carga de archivos en github.
