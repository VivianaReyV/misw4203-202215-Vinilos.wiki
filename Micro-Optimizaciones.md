# Corrutinas:

Se implementan corrutinas en el NetworkServiceAdapter para simplificar el código que se ejecuta de forma asíncrona. Esto permite administrar tareas de larga duración evitando bloqueos en el hilo principal de la aplicación y aumentando la productividad de la misma.

![image](https://user-images.githubusercontent.com/98714816/202551852-bc699e9e-4b4f-4d1d-ad6e-82cc16e094fb.png)
![image](https://user-images.githubusercontent.com/98714816/202551936-0ba57140-057d-4434-9e65-b6195c917bfb.png)

<br><br>

# Librerías para caching de imágenes: Glide

Se implementa la librería Glide para optimización en caching de imágenes, para álbumes y artistas.

![image](https://user-images.githubusercontent.com/98714816/202553687-622c3109-45ec-4116-ae12-508170baa3e5.png)
![image](https://user-images.githubusercontent.com/98714816/202553815-519c0bb0-9021-4716-ab7d-f1f6061ad201.png)

<br><br>

# Kotlin y Linting

Se realizan ajustes de los errores encontrados en Android (Linting) y Kotling, inspeccionando el código. <br>
Dentro de los principales ajustes realizados se encuentran:
* Eliminación de archivos, recursos y elementos innecesarios
* Eliminación de objetos y llamados que no se estaban utilizando
* Corrección de tipos de medidas y tamaños que se deben utilizar según parámetros (texto, márgenes, etc)
* Eliminar código y declaraciones redundantes

| Antes |
| ----- |
| ![image](https://user-images.githubusercontent.com/98714816/202818273-6c5d1f82-8dc1-40e2-a5bb-80bb4c6536d1.png) |
| Después |
| ![image](https://user-images.githubusercontent.com/98714816/202818314-5414dbd0-900a-4b61-ab0d-ee33905868d1.png) |

<br><br>

# Exceso de GPU:

Usando la opción de desarrollador "Depurar exceso de GPU" se identifican y optimizan diferentes secciones de la aplicación: 
[https://github.com/VivianaReyV/misw4203-202215-Vinilos/pull/101](https://github.com/VivianaReyV/misw4203-202215-Vinilos/pull/101)

Se pueden ver los vídeos completos de esta validación (antes y después) [aquí](https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EkA48dxxoqBGmPoWlCixbQ4BSUjhMmqIKc8bMtH8Mwhx7A?e=n5QYfg). No se sube aquí mismo por limitaciones de tamaño.

| Antes | Después |
| --- | ----------- |
| Header | Title |
| ![image](https://user-images.githubusercontent.com/16799843/202830924-74842fa0-0c39-49d4-9322-9a265afcb637.png) | ![image](https://user-images.githubusercontent.com/16799843/202830822-e352f5e4-c564-488c-90f9-6792d5f9b66b.png) |
| ![image](https://user-images.githubusercontent.com/16799843/202830881-d74bd9b6-95c7-4f23-9c29-fff5bf8a5679.png) | ![image](https://user-images.githubusercontent.com/16799843/202830718-a7e194bf-ec40-4e0b-9c61-ae236cb79fd2.png) |
| ![image](https://user-images.githubusercontent.com/16799843/202830895-d0c02050-7f5c-4c61-aea4-be63982a9872.png) | ![image](https://user-images.githubusercontent.com/16799843/202830782-79727904-8537-4bc7-a7b2-00e80478faa6.png) |
| ![image](https://user-images.githubusercontent.com/16799843/202830912-6efee98e-7ece-468c-8cb7-929fdef641a8.png) | ![image](https://user-images.githubusercontent.com/16799843/202830800-495191e9-cf78-4749-9802-1e543d3cfb5f.png) |
| ![image](https://user-images.githubusercontent.com/16799843/202830947-4a1304d5-f4b9-40c2-a6db-c942a2d356e3.png) | ![image](https://user-images.githubusercontent.com/16799843/202830845-9386ce9e-5a40-4454-9818-1fb78c0c6f8b.png) |
| ![image](https://user-images.githubusercontent.com/16799843/202830965-5fe1397b-b233-486f-b851-1d7f8a835d9c.png) | ![image](https://user-images.githubusercontent.com/16799843/202830858-6501a305-66fd-439c-8de2-1b3952d8e1f0.png) |

<br><br>

