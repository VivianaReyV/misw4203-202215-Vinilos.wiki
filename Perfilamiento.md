#### A continuación se presentan los perfiles tomados a la aplicación Vinilos en dos momentos y su respectiva comparación:
1. Sin haber realizado micro-optimizaciones
2. Con micro-optimizaciones implementadas

Los perfilamientos y comparaciones se realizan en 1 dispositivo físico y 1 emulador. 

<br>

> ## Perfiles:
|Sin micro-optimizaciones | Con micro-optimizaciones|
|:----|:----|
|Pixel 6 API 22|Pixel 6 API 22|
|![image](https://user-images.githubusercontent.com/98714816/202875738-d6e7c2e0-8b65-49ae-badb-ee97084bb784.png)|![image](https://user-images.githubusercontent.com/98714816/202874905-c6ba5e27-c0ed-4bf9-945b-ffd6720cf323.png)|
|Xiaomi 2107113SG|Xiaomi 2107113SG|
|![image](https://user-images.githubusercontent.com/98714816/202885825-59f39540-7832-4688-854a-97393f1c23f5.png)|![image](https://user-images.githubusercontent.com/98714816/202885844-fbb04062-4a1f-4792-ae95-b3a57428d64e.png)|

<br><br>

> ## Comparación:

#### CPU:
Aunque el cambio es mínimo y a simple vista no se distingue lo suficiente, para todos los dispositivos se puede evidenciar que el consumo de CPU es más bajo una vez realizadas las micro-optimizaciones. <br>
Tomando como ejemplo el emulador, sin micro-optimizaciones se visualizan tres picos altos de consumo de CPU, los cuales se producen en los momentos:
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

#### Memoria:
En cuanto a consumo de memoria, en todos los dispositivos es posible evidenciar la disminución de la misma cuando se implementan las micro-optimizaciones. En ambos perfiles el consumo de memoria se mantiene bajo al iniciar la aplicación mientras se mantiene en el "home" y aumenta al iniciar la navegación en "álbumes" (lista - detalle y creación), sin embargo, al moverse a la navegación de "artistas" el consumo de memoria vuelve a bajar. Esto puede ser posiblemente porque en esta última navegación no se consumen tantos recursos como en la navegación de álbumes. <br>
Para el caso del dispositivo Xiaomi 2107113SG, por ejemplo, podemos evidenciar que antes de implementar las micro-optimizaciones, el pico más alto en consumo de memoria fue de 200 MB, y una vez implementadas las micro-optimizaciones, el pico más alto en consumo de memoria fue de 175 MB.

#### Energía:
En base al consumo de energía, al igual que en la gráfica de consumo de memoria, para todos los dispositivos es posible evidenciar el cambio ya que en este caso, para el perfil sin micro-optimizaciones el consumo es mucho más alto que para el perfil con micro-optimizaciones, alcanzando incluso niveles muy altos de consumo en ciertos picos. <br>
Para el ejemplo del emulador, se puede visualizar que los picos más altos en consumo de energía sin micro-optimizaciones se presentan en los siguientes puntos:
* Click en "Crear álbum"
* Cargar lista de artistas

Para el caso del consumo de energía con micro-optimizaciones se presentan más picos altos en los momentos en que se "clickea" sobre una función o se realiza un cambio de actividad, pero en los demás momentos "estáticos" se mantiene un consumo de energía mucho más bajo. Los picos más altos de consumo se evidencian en:
* Cargar lista de álbumes
* Cargar detalle de un álbum
* Click en "Crear álbum"
* Cargar lista de artistas
* Cargar detalle de un artista
* Cargar vista del Home

Dispositivo | Sin micro-optimizaciones | Con micro-optimizaciones |
| ------- | ------- | -------- |
| Pixel 6 API 22 | consumo promedio entre niveles bajo-medio | consumo promedio en nivel bajo |
| Xiaomi 2107113SG | consumo promedio en nivel bajo | consumo promedio en nivel bajo |

<br><br>

> ## Detalle de micro-optimizaciones por dispositivo:

|Emulador|Optimización|Sin micro-optimizaciones|Con micro-optimizaciones|
|:----|:----|:----|:----|
|Pixel 6 API 22|CPU|![image](https://user-images.githubusercontent.com/98714816/202875270-013895eb-30c8-4298-8ccf-40dc3baa4311.png)|![image](https://user-images.githubusercontent.com/98714816/202874953-86cb8789-5c77-43bd-90c0-24a76adb3867.png)|
|Pixel 6 API 22|Memoria|![image](https://user-images.githubusercontent.com/98714816/202885182-4f117315-4d15-4f41-a022-2a3edf7aa324.png)|![image](https://user-images.githubusercontent.com/98714816/202874971-66038bf7-7dd6-4924-9b74-426a8ad10a05.png)|
|Pixel 6 API 22|Energía|![image](https://user-images.githubusercontent.com/98714816/202885678-fc4612dc-be77-4945-ab40-7c7143ed4e38.png)|![image](https://user-images.githubusercontent.com/98714816/202874999-32c8f4c7-9363-4303-88d7-22903fd3861b.png)
|Xiaomi 2107113SG|CPU|![image](https://user-images.githubusercontent.com/98714816/202885883-52f2012d-9d87-4c81-8d32-fa2e3a94d5f5.png)|![image](https://user-images.githubusercontent.com/98714816/202885933-7d2f3a1c-0bc7-415a-a306-41b66b5b3fbf.png)|
|Xiaomi 2107113SG|Memoria|![image](https://user-images.githubusercontent.com/98714816/202885899-b047c18b-1cb7-4d8a-afe7-0c079e31c4fe.png)|![image](https://user-images.githubusercontent.com/98714816/202885953-a0e9b1b3-addf-4291-a9f6-b9ae4d8e0b8e.png)|
|Xiaomi 2107113SG|Energía|![image](https://user-images.githubusercontent.com/98714816/202885907-2d485d7c-06a5-49ed-9b5f-866c6c901459.png)|![image](https://user-images.githubusercontent.com/98714816/202885972-2f6b32cc-b5c5-43b4-b7ff-47e5201e6e23.png)|

<br><br>

> ### _NOTA_
_Si desea obtener más detalle de alguna imagen, puede abrirla en una nueva pestaña para cargarla en mejor tamaño_
