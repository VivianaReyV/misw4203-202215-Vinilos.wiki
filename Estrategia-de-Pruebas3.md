# Estrategia de pruebas aplicación móvil Vinilos 

En el presente documento se encuentra la estrategia de pruebas propuesta para la aplicación Vinilos. En ella se encuentra la información general, la arquitectura de la aplicación, y las pruebas a realizar sobre la misma.

## 1. Aplicación bajo pruebas
**1.1 Nombre de la aplicación:** Vinilos <br>
**1.2 Versión:** 3.0 <br>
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

**1.5 Arquitectura de la aplicación:** [Arquitectura App Vinilos](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Arquitectura3) <br>
**1.6 Modelo de GUI – Mocks:** [Mocks Figma - Vinilos](https://www.figma.com/file/bzmjCvTvudk3ZiDyUuTupE/Vinilos?node-id=0%3A1) <br>

## 2. Contexto de la estrategia de pruebas: 
**2.1 Objetivos:** 
* Validar y verificar la calidad de los componentes construidos, y de la totalidad del software como único sistema. 
* Realizar pruebas de interfaz gráfica a la aplicación móvil Android. 
* Detectar defectos funcionales del sistema o sus componentes. 
* Documentar las pruebas realizadas para registrar el funcionamiento alcanzado de la aplicación. 
* Evaluar el mejoramiento de performance de la aplicación tras realizar micro-optimizaciones a la misma.
* Realizar un análisis de accesibilidad de la aplicación.

**2.2 Duración de las pruebas:** <br><br> 
Sprint 3 →  estimación: 16 horas 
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
* Pruebas de desempeño
* Pruebas de reconocimiento aleatorias 
* Pruebas de reconocimiento de exploración sistemática
* Pruebas de accesibilidad: AccessibilityScanner

**2.5 Distribución de esfuerzo:** <br>

![image](https://user-images.githubusercontent.com/98714816/204601000-c1a79de6-e64e-4d33-9622-596eab9a4459.png)

## Distribución de pruebas por HUs

### [HU07 Consultar listado de coleccionistas](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU07)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de la lista de coleccionistas, verificar su visualización
2. Verificar que el botón crear coleccionista exista en la vista del catálogo de coleccionistas
3. Verificar que se muestre el ítem de coleccionistas en el menú

#### Pruebas manuales
1. Verificar que existe en el menú de navegación la opción de coleccionistas
2. Verificar que existan los ítems de la lista y sus detalles
3. Verificar que exista el botón de crear coleccionistas


### [HU08 Consultar la información detallada de un coleccionista](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU08)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de detalle de coleccionista, verificar su visualización.
2. Verificar que detalle de coleccionista contenga el nombre del coleccionista
3. Verificar que detalle de coleccionista contenga una imagen de perfil

#### Pruebas manuales
1. Verificar que la información mostrada del coleccionista coincida con el coleccionista seleccionado en la lista
2. Verificar que se visualice el nombre del coleccionista, el número telefónico y el correo electrónico
3. Verificar que se muestre la imagen de perfil del coleccionista o una imagen por defecto en caso de no tener una
4. Verificar que al tocar la flecha de atrás regrese a la lista de coleccionistas


### [HU02 - Crear un coleccionista](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU02)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista "crear coleccionista".
2. Crear un coleccionista con los campos correctos y verificar que sea creado.
3. Intentar crear un coleccionista sin nombre.
4. Intentar crear un coleccionista sin número telefónico.
5. Intentar crear un coleccionista sin correo electrónico.
6. Intentar crear un coleccionista con correo electrónico inválido.

#### Pruebas manuales
1. Crear un coleccionista con los campos correctos y verificar que sea creado y aparezca en la lista de coleccionistas.
2. Verificar que la opción "ir atrás" funcione antes de llenar el formulario.
3. Crear un coleccionista con los campos correctos.


 *** 

<br><br>

## Pruebas de accesibilidad (AccessibilityScanner)

Realizar pruebas de accesibilidad de forma manual navegando sobre todo el sitio implementando aplicaciones para la identificación de mejoras de accesibilidad (navegación general sobre toda la aplicación/todas las historias):
* AccesibilityScanner: identificar mejoras de accesibilidad sobre el sitio. <br>
* TalkBack: Identificar errores en la navegación guiada por voz.

## Pruebas de reconocimiento y exploración sistemática (Android Monkey y Firebase TestLab):
* Realizar pruebas de reconocimiento con *Android Monkey*. Realizar multiples ejecuciones con diferentes parámetros de configuración para determinar posibles errores en la aplicación relacionados con navegación, excepciones de seguridad, timeouts, y cualquier tipo de error que ocasione que la aplicación se cierre. <br>

* Realizar pruebas de exploración sistemática con la aplicación *Firebase TestLab*, utilizando el APK de la aplicación en su versión `v3.0.0`. Esta aplicación nos entrega un reporte en el que se incluyen resultados de performance y accesibilidad de la aplicación. <br>

## Pruebas de desempeño:
Para la realización de pruebas de desempeño se ejecutan perfilamientos de la aplicación en dos momentos y se ejecuta un análisis comparativo que permita evidenciar los cambios en cuanto a progreso del rendimiento de la aplicación:
1. Antes de implementar micro-optimizaciones a la aplicación
2. Después de implementar micro-optimizaciones a la aplicación

Las micro-optimizaciones implementadas se encuentran [aquí](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Micro-Optimizaciones2).  En base a estas micro-optimizaciones se espera encontrar mejoras notorias en el desempeño de la aplicación que incluyan disminución de consumo de memoria y energía, y aumento de rendimiento de la CPU.

<br><br>
> ### _Nota_
_Pruebas de humo: Validación de las funcionalidades principales construidas en la versión anterior del sistema._

