# Estrategia de pruebas aplicación móvil Vinilos 

En el presente documento se encuentra la estrategia de pruebas propuesta para la aplicación Vinilos. En ella se encuentra la información general, la arquitectura de la aplicación, y las pruebas a realizar sobre la misma.

## 1. Aplicación bajo pruebas
**1.1 Nombre de la aplicación:** Vinilos <br>
**1.2 Versión:** 1.0 <br>
**1.3 Descripción:** Vinilos es una aplicación móvil que permite a un coleccionista guardar sus preferencias de álbumes musicales y artistas. Mediante el flujo de la aplicación es posible listar los álbumes, artistas y coleccionistas junto con el detalle de cada uno. También existen las funcionalidades de crear álbumes y coleccionistas. <br>
**1.4 Funcionalidades core:**
* Listar coleccionistas 
* Listar álbumes 
* Listar artistas 
* Detallar coleccionista 
* Detallar álbum 
* Detallar artista 
* Crear coleccionista 
* Crear álbum 

**1.5 Arquitectura de la aplicación:** [Arquitectura App Vinilos](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Arquitectura) <br>
**1.6 Modelo de GUI – Mocks:** [Mocks Figma - Vinilos](https://www.figma.com/file/bzmjCvTvudk3ZiDyUuTupE/Vinilos?node-id=0%3A1) <br>

## 2. Contexto de la estrategia de pruebas: 
**2.1 Objetivos:** 
* Validar y verificar la calidad de los componentes construidos, y de la totalidad del software como único sistema. 
* Realizar pruebas de interfaz gráfica a la aplicación móvil Android. 
* Detectar defectos funcionales del sistema o sus componentes. 
* Documentar las pruebas realizadas para registrar el funcionamiento alcanzado de la aplicación. 

**2.2 Duración de las pruebas:** <br><br> 
Sprint 1 →  11 horas 
<br><br>
**2.3 Presupuesto de pruebas:** <br><br>
**2.3.1 Recursos humanos:** <br> La aplicación Vinilos es desarrollada por cuatro ingenieros con conocimientos en desarrollo y pruebas de software.  <br> Como recursos humanos, serán los mismos ingenieros quienes realicen las pruebas necesarias de la aplicación móvil Android. Cada ingeniero cuenta con una disponibilidad de 8 horas semanales para el desarrollo de funcionalidades, pruebas de estas y, pruebas de la aplicación como un sistema. <br><br>
**2.3.2 Recursos computacionales:** <br>
La construcción de la aplicación Vinilos se realiza en el aplicativo Android Studio, el cual se ejecuta sobre un computador. Cada ingeniero debe contar con un computador que tenga como mínimo los siguientes requerimientos: 
* 8 GB RAM o más 
* 8 GB o más de espacio disponible en disco 
* Pantalla con una resolución mínima de 1280 x 800 

A continuación, se presentan los requerimientos que se encuentran en la página de Android Studio por tipo de máquina para la instalación del aplicativo: <br><br>
![image](https://user-images.githubusercontent.com/98714816/198890579-1a6ee8f3-ebff-425d-bf6e-9c74ef24b3bb.png)
![image](https://user-images.githubusercontent.com/98714816/198890632-ad8f4077-90ce-4c95-851c-ee57338487d7.png)
![image](https://user-images.githubusercontent.com/98714816/198890646-38e35f64-2dd6-44ef-88d2-1110cc5abe8f.png)
<br><br>
**2.4  Tipos de pruebas:**
* Pruebas de extremo a extremo: Espresso Recorder 
* Pruebas de análisis estático: LINT 

**2.5 Distribución de esfuerzo:** <br>

![image](https://user-images.githubusercontent.com/98714816/198920764-79d00a1d-4684-412c-9924-1191f969e930.png)

## Distribución de pruebas por HUs

### [HU03 Consultar catálogo de albumes](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU03)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de la lista de catálogos, verificar su visualización.
2. Verificar que el botón crear álbum exista en la vista del catálogo de albumes
3. Verificar que se muestre el item de álbum en el menú

#### Pruebas manuales
1. Verificación del ordenamiento de la lista, dependiendo de la creación del álbum para validar.
2. Verificar que existan los items de la lista y sus detalles 
3. Verificar que se muestre la imagen de portada en un item

### [HU01 Crear un álbum](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU01)
#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista "crear álbum".
2. Crear un álbum con los campos correctos y verificar que sea creado.
3. Intentar crear un álbum sin nombre.
4. Intentar crear un álbum sin descripción.
5. Intentar crear un álbum sin fecha de lanzamiento.
6. Intentar crear un álbum con formato invalido de fecha de lanzamiento.
7. Intentar crear un álbum sin portada.

#### Pruebas manuales
1. Crear un álbum con los campos correctos y verificar que sea creado y aparezca en la lista de álbumes.
2. Verificar que la opción decir atrás funcione antes de llenar el formulario.
3. Crear un álbum con los campos correctos cambiando el genero del álbum.
4. Crear un álbum con los campos correctos cambiando el discografía del álbum.
5. Crear un álbum con los campos correctos y una imagen de portada valida, verificando que aparezca en la lista de álbumes
6. Crear un álbum con los campos correctos y una imagen de portada invalida, verificando que aparezca en la lista de álbumes la imagen por defecto

### [HU04 Consultar la información detallada de un álbum](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU04)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de detalle de álbum, verificar su visualización.
2. Verificar que detalle de álbum contenga el título del álbum
3. Verificar que detalle de álbum contenga una portada

#### Pruebas manuales
1. Verificar que la información mostrada del álbum coincida con el álbum seleccionado en la lista 
2. Verificar que se visualice el nombre del álbum, la fecha de lanzamiento, el género al que pertenece, la discografía a la que pertenece y la descripción del álbum
3. Verificar que se muestre la imagen de portada del álbum o una imagen por defecto en caso de no tener una
4. Verificar que al tocar la flecha de atrás regrese a la lista de álbumes

### [HU05 Consultar listado de artistas](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU05)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de la lista de artistas, verificar su visualización
2. Verificar que se muestre el ítem de artistas en el menú

#### Pruebas manuales
1. Verificación del ordenamiento de la lista, dependiendo de la creación del artista para validar.
2. Verificar que existan los ítems de la lista y sus detalles 
3. Verificar que se muestre la imagen de portada en un ítem

### [HU06 Consultar la información detallada de un artista](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU06)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de detalle de artista, verificar su visualización.
2. Verificar que detalle del artista contenga el nombre del artista
3. Verificar que detalle del artista contenga una portada 

#### Pruebas manuales
1. Verificar que la información mostrada del artista coincida con el artista seleccionado en la lista 
2. Verificar que se visualice el nombre del artista y su descripción
3. Verificar que se muestre la imagen de portada del artista o una imagen por defecto en caso de no tener una
4. Verificar que al tocar la flecha de atrás regrese a la lista de artistas


