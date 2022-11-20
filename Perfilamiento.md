#### A continuación se presentan los perfiles tomados a la aplicación Vinilos en dos momentos:
1. Sin haber realizado micro-optimizaciones
2. Con micro-optimizaciones implementadas

#### La navegación de la página se presenta de la siguiente manera:
* Perfil de la aplicación sin micro-optimizaciones
* Perfil de la aplicación con micro-optimizaciones
* Comparación de los dos perfiles
* Detalle del perfil sin micro-optimizaciones
* Detalle del perfil con micro-optimizaciones

## Sin micro-optimizaciones:
![image](https://user-images.githubusercontent.com/98714816/202875738-d6e7c2e0-8b65-49ae-badb-ee97084bb784.png) <br>


## Con micro-optimizaciones:
![image](https://user-images.githubusercontent.com/98714816/202874905-c6ba5e27-c0ed-4bf9-945b-ffd6720cf323.png) <br>


## Comparación:

### CPU:
Aunque el cambio es mínimo y a simple vista no se distingue lo suficiente, se puede evidenciar que el consumo de CPU es más bajo una vez realizadas las micro-optimizaciones.
Sin micro-optimizaciones se visualizan tres picos altos de consumo de CPU, los cuales se producen en los momentos:
| Actividad | Consumo CPU |
| --------- | ----------- |
| Cargar lista de álbumes | 36% |
| Click al botón "Crear álbum" | 42% |
| Cargar lista de artistas | 46% |

Con micro-optimizaciones se visualizan de igual forma picos altos pero en estos el consumo de CPU es más bajo:
| Actividad | Consumo CPU |
| --------- | ----------- |
| Cargar lista de álbumes | 32% |
| Cargar detalle de álbum | 38% |
| Click al botón "Crear álbum" | 28% |

### Memoria:
En cuanto a consumo de memoria sí es posible evidenciar la disminución de la misma cuando se implementan las micro-optimizaciones. En ambos perfiles el consumo de memoria se mantiene bajo al iniciar la aplicación mientras se mantiene en el "home" y aumenta al iniciar la navegación en "álbumes" (lista - detalle y creación), sin embargo, al moverse a la navegación de "artistas" el consumo de memoria vuelve a bajar. Esto puede ser posiblemente porque en esta última navegación no se consumen tantos recursos como en la navegación de álbumes. 

### Energía:
En base al consumo de energía, al igual que en la gráfica de consumo de memoria, es posible evidenciar el cambio ya que en este caso, para el perfil sin micro-optimizaciones el consumo es mucho más alto que para el perfil con micro-optimizaciones, alcanzando incluso niveles muy altos de consumo en ciertos picos.
De igual manera, se puede visualizar que los picos más altos en consumo de energía sin micro-optimizaciones se presentan en los siguientes puntos:
* Click en "Crear álbum"
* Cargar lista de artistas

Para el caso del consumo de energía con micro-optimizaciones se presentan más picos altos en los momentos en que se "clickea" sobre una función o se realiza un cambio de actividad, pero en los demás momentos "estáticos" se mantiene un consumo de energía mucho más bajo. Los picos más altos de consumo se evidencian en:
* Cargar lista de álbumes
* Cargar detalle de un álbum
* Click en "Crear álbum"
* Cargar lista de artistas
* Cargar detalle de un artista
* Cargar vista del Home

| Sin micro-optimizaciones | Con micro-optimizaciones |
| ------- | -------- |
| consumo promedio entre niveles bajo-medio | consumo promedio en nivel bajo |

<br>

## Detalle CPU, memoria y energía sin micro-optimizaciones:

#### CPU:
![image](https://user-images.githubusercontent.com/98714816/202875270-013895eb-30c8-4298-8ccf-40dc3baa4311.png) <br>

#### Memoria:
![image](https://user-images.githubusercontent.com/98714816/202875285-caa05fed-91e0-4320-b85c-944cd5a5c2f6.png) <br>

#### Energía:
![image](https://user-images.githubusercontent.com/98714816/202875295-edc3ce47-af6d-4557-a66f-9683675ce801.png)

<br>

## Detalle CPU, memoria y energía con micro-optimizaciones:

#### CPU:
![image](https://user-images.githubusercontent.com/98714816/202874953-86cb8789-5c77-43bd-90c0-24a76adb3867.png) <br>

#### Memoria:
![image](https://user-images.githubusercontent.com/98714816/202874971-66038bf7-7dd6-4924-9b74-426a8ad10a05.png) <br>

#### Energía:
![image](https://user-images.githubusercontent.com/98714816/202874999-32c8f4c7-9363-4303-88d7-22903fd3861b.png) <br>

