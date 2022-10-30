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

**1.5 Diagrama de arquitectura:** <br>
![image](https://user-images.githubusercontent.com/98714816/198889692-02358cdd-d79f-4d42-9217-c8d58af724fe.png) <br>
**1.6 Diagrama de clases:** <br>
![image](https://user-images.githubusercontent.com/98714816/198889934-57618fe0-ebaf-45b4-834e-26f8ac0804bd.png) <br>
**1.7 Diagrama de paquetes:** <br><br> _**PENDIENTE**_ <br><br>
**1.8 Modelo de GUI – Mocks:** [Mocks Figma - Vinilos](https://www.figma.com/file/bzmjCvTvudk3ZiDyUuTupE/Vinilos?node-id=0%3A1) <br>

## 2. Contexto de la estrategia de pruebas: 
**2.1 Objetivos:** 
* Validar y verificar la calidad de los componentes construidos, y de la totalidad del software como único sistema. 
* Realizar pruebas de interfaz gráfica a la aplicación móvil Android. 
* Detectar defectos funcionales del sistema o sus componentes. 
* Documentar las pruebas realizadas para registrar el funcionamiento alcanzado de la aplicación. 

**2.2 Duración de las pruebas:** <br><br> _**PENDIENTE**_ <br><br>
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
* Pruebas de reconocimiento: Firebase Test Lab, por Google, y herramientas Open Source, como Droidbot, RIP e ITDroid. Test Lab, Droidbot y RIP son rippers puros 
* Pruebas de extremo a extremo: Espresso Recorder 
* Pruebas automatizadas: Pruebas de unidades y pruebas de instrumentación 
* Pruebas de análisis estático: LINT 

**2.5 Distribución de esfuerzo:** <br>




