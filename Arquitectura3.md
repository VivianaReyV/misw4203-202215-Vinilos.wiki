# Diagramas de arquitectura de la aplicación móvil Vinilos

## Diagrama de componentes
Componentes planteados para la construccción de la aplicación y el punto de entrada de interacción del usuario con la misma. <br>
El sistema consta de tres componentes principales, _Aplicación Android_, el cual se basa en la interfaz de usuario y la lógica de dominio y conexiones, _Servicios Aplicación_, el cual consta de la lógica de consumo de servicios API REST por parte de la aplicación, y _Data de la aplicación_, en la cual se implementa el registro y consumo de datos generados en el app. <br><br>
![image](https://user-images.githubusercontent.com/98714816/200145404-5840a94e-4aff-4bb6-bd43-5af33817f9e9.png)

## Diagrama de clases
Diagrama de clases base entregado por TSDC para la construcción de la aplicación. <br>
![image](https://user-images.githubusercontent.com/98714816/200145415-594b89d9-ae0b-4711-9d97-27fedf39b166.png)

## Diagrama de paquetes

Diagrama con los paquetes y clases construidas hasta el Sprint 3. A medida que vaya creciendo la aplicación se irá modificando el diagrama teniendo en cuenta las clases que se van agregando al desarrollo.
En el diagrama es posible evidenciar la implementación de los patrones de diseño MVVM, Repository y Service Adapter, en donde la mayoría de la implementación hasta ahora desarrollada está enfocada a Albums, Artistas (Performers). <br>

Item | Funcionalidad 1 | Funcionalidad 2 | Funcionalidad 3
-- | -- | -- | -- 
Artistas | Listar artistas | Detalle artista | -
Álbumes | Listar álbumes | Detalle álbum | Crear álbum
Coleccionistas | Listar coleccionistas | Detalle coleccionista | Crear coleccionista

<br>

![image](https://user-images.githubusercontent.com/98714816/204403762-bad986c3-0927-4e6f-b909-fab9cebaa097.png)


> **_NOTA:_** Se realizan modificaciones en el diagrama de paquetes. <br>
Los diagrama de clases y componentes se mantienen consistentes con las nuevas implementaciones de código.