#### A continuación se presentan los perfiles tomados para la ejecución de las historias desarrolladas en la ietración 3 a aplicación Vinilos en dos momentos y su respectiva comparación:
1. Sin haber realizado micro-optimizaciones
2. Con micro-optimizaciones implementadas

El perfil se basa en realizar el siguiente proceso:
1. Abrir la aplicación
2. Navegar a la lista de coleccionistas
3. Abrir el detalle de un coleccionista
4. Volver a la lista de coleccionistas
5. Crear un coleccionista
6. Volver a la lista de coleccionistas
7. Volver al home de la aplicación

Los perfilamientos y comparaciones se realizan en 1 dispositivo físico y 1 emulador. 

Para el presente análisis las comparaciones de micro optimizaciones que se tienen en cuenta son las ejecutadas en Lint y Kotlin ya que las corrutinas se implementaron desde la construcción base de las historias.

<br>

> ## Perfiles:
|Sin micro-optimizaciones | Con micro-optimizaciones|
|:----|:----|
|Nexus 5X API 33|Nexus 5X API 33|
|![image](https://user-images.githubusercontent.com/98714816/205445742-c7f95442-a860-4818-a3d4-30973462f965.png)| ![image](https://user-images.githubusercontent.com/98714816/205440030-b71301e6-988f-48b0-892e-208ebcb39945.png)
|Xiaomi 2107113SG|Xiaomi 2107113SG|
|<img width="1544" alt="Screen Shot 2022-12-04 at 5 08 20 PM" src="https://user-images.githubusercontent.com/16799843/205518416-e27de478-d0b6-4b7d-a38b-090f8903c3b8.png">|<img width="1545" alt="Screen Shot 2022-12-04 at 4 57 25 PM" src="https://user-images.githubusercontent.com/16799843/205518111-1b0590dc-c89e-4d7b-ad4a-558e660d378d.png">|

<br><br>

> ## Comparación:

#### CPU:

Cuando se ejecuta el perfil sin micro optimizaciones, los picos más altos en consumo de CPU se generan en cinco puntos, al cargar la aplicación, al cargar la lista de coleccionistas, al cargar el detalle del coleccionista, al crear el coleccionista y volver a la lista, y al volver al home. Al momento de cargar la lista de coleccionistas por primera vez se puede evidenciar un pico alto un poco más prolongado que los demás, esto se debe a la demora de la red en traer la lista de coleccionistas puesto que es un poco extensa.
<br>
Es posible evidenciar picos altos de consumo de CPU **con micro-optimizaciones**, estos picos se generan siempre al cargar la lista de coleccionistas. Asumimos que esto se puede estar generando debido a que en el momento de realizar el perfilamiento, la lista de coleccionistas que se trae del servicio es un poco extensa.

#### Memoria:

Sin micro optimizaciones es posible evidenciar que aunque los consumos de memoria no son tan altos, se generan demasiados picos al momento de originar nuevas interacciones en la aplicación, no es un consumo estándar. Y el consumo más alto (el mayor pico) se presenta al momento de cargar por primera vez la lista de coleccionistas.
<br>
Con micro optimizaciones, el pico más alto en cuanto a consumo de memoria es de 99.2 MB y se presenta al igual que en consumo de CPU, al momento de cargar por primera vez la lista de coleccionistas. Sin embargo, se logra visualizar que el consumo de memoria durante el periodo de interacción con la aplicación se mantiene en niveles bajos.

#### Energía:

Sin micro optimizaciones se presentan varios picos de energía altos, los cuales se presentan al cargar la aplicación, y cada vez que se carga la lista de coleccionistas. Además de esto, es posible visualizar que los picos de energía se mantienen altos por mayores intervalos de tiempo.
<br>
Al igual que en consumo de CPU y Memoria, con micro optimizaciones se puede evidenciar que el consumo de energía es bajo y los picos más altos se presentan al cargar la aplicación y al cargar la lista de coleccionistas por primera vez.


<br><br>

> ## Detalle de micro-optimizaciones por dispositivo:

|Emulador|Optimización|Sin micro-optimizaciones|Con micro-optimizaciones|
|:----|:----|:----|:----|
|Nexus 5X API 33|CPU|![image](https://user-images.githubusercontent.com/98714816/205445940-72ef2066-f3c9-47ab-b801-a97cbdada715.png)|![image](https://user-images.githubusercontent.com/98714816/205444576-30b3cfea-bc0a-46c4-b012-de375b172d65.png)|
|Nexus 5X API 33|Memoria|![image](https://user-images.githubusercontent.com/98714816/205446141-cab219c3-7fb2-4b04-ad5b-e60cf994c609.png)|![image](https://user-images.githubusercontent.com/98714816/205444953-63e769c8-3a49-47be-b33a-51cae45d8b68.png)|
|Nexus 5X API 33|Energía|![image](https://user-images.githubusercontent.com/98714816/205446290-112cedfb-ae97-41d8-8b8c-ec1d96f11ca2.png)|![image](https://user-images.githubusercontent.com/98714816/205445054-c6cfcc10-de20-472f-9272-121b1fb6125f.png)|
|Xiaomi 2107113SG|CPU|<img width="1273" alt="Screen Shot 2022-12-04 at 5 08 46 PM" src="https://user-images.githubusercontent.com/16799843/205518367-ac4c67df-3f85-4d1c-91aa-f8a58d30c7d3.png">|<img width="1272" alt="Screen Shot 2022-12-04 at 4 58 35 PM" src="https://user-images.githubusercontent.com/16799843/205518081-8b9d8531-6f0c-4e23-9b61-1af62fa4256f.png">|
|Xiaomi 2107113SG|Memoria|<img width="1272" alt="Screen Shot 2022-12-04 at 5 09 06 PM" src="https://user-images.githubusercontent.com/16799843/205518360-ba409642-a8f7-4b03-b43c-9fda5bcdef4b.png">|<img width="1299" alt="Screen Shot 2022-12-04 at 4 59 48 PM" src="https://user-images.githubusercontent.com/16799843/205518078-4846c62c-6e72-46a0-b651-1a40147a526d.png">|
|Xiaomi 2107113SG|Energía|<img width="1408" alt="Screen Shot 2022-12-04 at 5 09 22 PM" src="https://user-images.githubusercontent.com/16799843/205518356-7a9b73dc-53ab-4db8-a92f-9b606393bf70.png">|<img width="1536" alt="Screen Shot 2022-12-04 at 5 00 46 PM" src="https://user-images.githubusercontent.com/16799843/205518076-8c5a87d5-a360-4507-82ac-0c2fde607a63.png">|

<br><br>

> ### _NOTA_
_Si desea obtener más detalle de alguna imagen, puede abrirla en una nueva pestaña para cargarla en mejor tamaño_
