## Android Monkey
Se realizan multiples ejecuciones con *Android Monkey* en las cuales se evidencia que debido a que la aplicación no requiere realizar operaciones de procesamiento grandes, y las peticiones al API se encuentran controladas, no se identifican errores que ocasionen que la aplicación se cierre o se bloquee. <br>
La principal configuración para las pruebas fue: <br>
`adb shell monkey -p com.example.vinilos -v --throttle 250 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 -s 1109 5000` <br>
En donde:<br>
* Se limita la prueba al paquete `-p com-example.vinilos`
* Se utiliza un retraso entre events de 250ms `--throttle 250`, con el fin de poder identificar visualmente los eventos que se iban realizando en la aplicación
* Porcentaje de eventos de navegación básicos en 0 `--pct-nav 0`
* Porcentaje de eventos de navegación principales en 0 `--pct-majornav 0`
* Porcentaje de eventos clave del sistema en 0 `--pct-syskeys 0`
* Se realizan pruebas con diferentes semillas pero se graba la pantalla para la prueba con la semilla `-s 1109`
* Se envían 5000 eventos
<br>
A continuación se presenta un vídeo de una de las ejecuciones de los monkeys:

https://user-images.githubusercontent.com/16799843/205475030-cc50af0a-b0a7-4903-84b5-881194ed4852.mp4

<br>

## Firebase TestLab
Se realizan pruebas de exploración sistemática utilizando la aplicación Firebase TestLab de google. La prueba se realiza para un dispositivo **Pixel 5 Api level 30*** con una duración de 5 minutos y 8 segundos. <br>
El resultado final de la prueba fue exitoso con la realización de 249 acciones para 25 pantallas. <br><br>
<img width="678" alt="Screen Shot 2022-12-03 at 12 56 39 PM" src="https://user-images.githubusercontent.com/16799843/205455018-1274d12f-5c28-4dfd-afac-6a0c3829b715.png">
<br><br>

### Resultados de performance:
Se identifica principalmente un pico en el uso de CPU en el momento de carga del listado de artistas, y un crecimiento constante con el uso de la aplicación a medida en que se avanza por las diferentes pantallas. El uso mas grande de memoria se mantiene cercano a los 200 Kb, y en la mayor parte de la prueba el uso de CPU está por debajo del 10%.

<img width="1250" alt="Screen Shot 2022-12-03 at 1 05 12 PM" src="https://user-images.githubusercontent.com/16799843/205455408-34c5768f-b565-4384-acbb-bd2c4bc239e1.png">

<img width="1228" alt="Screen Shot 2022-12-03 at 1 05 32 PM" src="https://user-images.githubusercontent.com/16799843/205455431-dc1ce5f6-7765-415b-9861-3f703ad6aade.png">
<br><br>

### Resultados de accesibilidad:
Se identifican 8 problemas menores relacionados con el contraste de algunos elementos principalmente cuando el menú de navegación está abierto, el cual es un escenario bastante común ya que se incluye una sombra para quitar visibilidad al contenido que se encuentra en background. Por otro lado, hay issues relacionados con las etiquetas de algunos elementos creados que tienen los mismos nombres, ya que la creación de estos elementos no tiene restricciones, podría mejorarse al incluir alguna restricción del lado del API para no tener elementos con los mismos nombres.<br><br>

<img width="1127" alt="Screen Shot 2022-12-03 at 1 10 28 PM" src="https://user-images.githubusercontent.com/16799843/205455627-4528569a-9f06-462b-b9a2-b86075e7d667.png">
<br>
<img width="976" alt="Screen Shot 2022-12-03 at 1 10 53 PM" src="https://user-images.githubusercontent.com/16799843/205455644-30da328f-59df-41f9-9dd4-6bd0236cc424.png">


Gráfico de rastreo construido por Firebase: <br>
![grafo](https://user-images.githubusercontent.com/16799843/205455076-c24ac1f8-05cf-44fd-9412-efc4b00341f5.png)