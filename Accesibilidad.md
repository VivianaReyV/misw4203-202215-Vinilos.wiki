Con el fin de mejorar la accesibilidad de la aplicación, utilizamos la aplicación **Prueba de accesibilidad** y revisamos una a una las diferentes pantallas siguiendo el flujo de todas las historias de usuarios implementadas en el MVP. <br><br>
Esta aplicación identifica y retorna un reporte de acciones a realizar para mejorar la accesibilidad de la aplicación (tamaños, contrastes de color, etc). A partir de este reporte, se ajustó el código y se realizaron pruebas hasta alcanzar un reporte sin más cambios requeridos. <br>

En la siguiente tabla, se presenta un antes y un después de la aplicación, y un resumen de los ajustes para cada pantalla: <br>

| Antes | Después | Ajustes |
| ----- | ------- |----|
![1  Home 1](https://user-images.githubusercontent.com/16799843/204151192-67b8b272-281b-4e9f-befe-a3c5fdc70b2c.png)|![1  Home 2](https://user-images.githubusercontent.com/16799843/204151193-a6bb0d94-32eb-4c15-b884-1f2482e2488d.png)| * Se cambia color de fondo de la barra principal para aumentar el contraste con los títulos y el icono de menu hamburguesa. <br> * Se ajusta layout para permitir que el texto se amplíe. ||![2  Menu 1](https://user-images.githubusercontent.com/16799843/204151194-41282718-dd9a-4263-be83-36b050e0af1a.png)|![2  Menu 2](https://user-images.githubusercontent.com/16799843/204151195-18fc77c7-7136-4dfe-9954-881714fe75df.png)| * Se cambiar color de los elementos seleccionados y background con el fin de aumentar el contraste. <br> * Se ajusta LayoutParams para permitir que el texto se amplíe tanto para la sección del header como para cada elemento del menú.|
|![3  Album list 1](https://user-images.githubusercontent.com/16799843/204151196-d480b3a9-6b12-4773-90f3-833900bf787e.png)|![3  Album list 2](https://user-images.githubusercontent.com/16799843/204151197-0f4be981-e7db-4d1d-a8dc-9f9c1187a30b.png)| * Se ajusta layout para permitir que el texto crezca. <br> * Se cambia colores de botón de crear para aumentar el contraste con el fondo blanco. <br> * El contraste del header se ajustó en un paso anterior |
|![4  Album detail 1](https://user-images.githubusercontent.com/16799843/204151198-bde325ea-70c2-426c-b5d8-081cdd666f04.png)|![4  Album detail 2](https://user-images.githubusercontent.com/16799843/204151199-ed56480b-bc4a-4885-91f2-641da45dc946.png)| * El contraste del header se ajustó en un paso anterior |
|![5  Album create 1](https://user-images.githubusercontent.com/16799843/204151201-3ab5a080-f09d-42be-a37a-804b89598b58.png)|![5  Album create 2](https://user-images.githubusercontent.com/16799843/204151202-0c1b3c1b-b734-48cd-be1f-32c0cc8521d3.png)| * Se ajustan text views para permitir que el texto crezca y se asigna una altura mínima de 48dp. <br> * Se incluye atributo labelFor para relacionar los editText con su correspondiente label. <br> * El contraste del header se ajustó en un paso anterior |
|![6  Album created 1](https://user-images.githubusercontent.com/16799843/204151205-e18c3781-307c-4fd2-ba42-21602f2b54a7.png)|![6  Album created 2](https://user-images.githubusercontent.com/16799843/204151206-6ddaad32-2fd5-4370-baf4-5a2389f7bff5.png)| * El tamaño ajustable se modificó en un paso anterior <br> * El contraste del header se ajustó en un paso anterior |
|![7  Performer list 1](https://user-images.githubusercontent.com/16799843/204151207-880e1a28-31c4-4cff-854b-df656b179cd1.png)|![7  Performer list 2](https://user-images.githubusercontent.com/16799843/204151208-7008183e-7b81-4a2f-a220-bbd7ea56e633.png)| * Se ajusta layout para permitir que el texto crezca. <br> * Se cambia colores de botón de crear para aumentar el contraste con el fondo blanco. <br> * El contraste del header se ajustó en un paso anterior|
|![8  Performer detail 1](https://user-images.githubusercontent.com/16799843/204151210-a37de60a-3c7f-45f0-8e54-f56ca3f67cd5.png)|![8  Performer detail 2](https://user-images.githubusercontent.com/16799843/204151212-f796fb66-3e47-4a83-94ef-5c7e31f5fdb6.png)|* El contraste del header se ajustó en un paso anterior|
|![9  Collector list 1](https://user-images.githubusercontent.com/16799843/204151213-39abb5ca-d53e-4c56-b252-dc52055fdfb0.png)|![9  Collector list 2](https://user-images.githubusercontent.com/16799843/204151214-40fd1e6e-15e9-4d7f-93a5-f54dc88ce51a.png)|* Se ajusta layout para permitir que el texto crezca. <br> * Se cambia colores de botón de crear para aumentar el contraste con el fondo blanco. <br> * Se cambia la imagen por defecto (cuando el coleccionista no tiene imagen) por una con mayor contraste para el fondo blanco<br> * El contraste del header se ajustó en un paso anterior|
|![10  Collector detail 1](https://user-images.githubusercontent.com/16799843/204151216-3a064acc-bba3-4ec6-94f2-1af1f4a14a7b.png)|![10  Collector detail 2](https://user-images.githubusercontent.com/16799843/204151218-c35b5cbd-0fb7-473a-bb47-16d405f386ac.png)| * Se cambia imagen por defecto por una con mayor contraste <br> * Se cambia color del label "Artistas favoritos" para incrementar el contraste <br> * El contraste del header se ajustó en un paso anterior |
|![11  Collector create 1](https://user-images.githubusercontent.com/16799843/204151219-d081db9e-292e-449c-902b-eefa063803af.png)|![11  Collector create 2](https://user-images.githubusercontent.com/16799843/204151220-db572623-f186-412b-a9cc-0e6294295fc1.png)| * Se ajustan text views para permitir que el texto crezca y se asigna una altura mínima de 48dp. <br> * Se incluye atributo labelFor para relacionar los editText con su correspondiente label. <br> * El contraste del header se ajustó en un paso anterior |
|![12  Collector created 1](https://user-images.githubusercontent.com/16799843/204151221-07890bd0-b654-484d-87db-de143b9648ee.png)|![12  Collector created 2](https://user-images.githubusercontent.com/16799843/204151222-45957e52-fc6d-4b5a-8f2a-a7a8b587ca32.png)| * El contraste de la imagen por defecto, contraste del header, y propiedad de layout para permitir que el texto crezca se ajustaron en un paso anterior.|
<br>

## Talkback:
Se realizaron pruebas manuales con la aplicación **Talkback** en las cuales se puede observar la mejoría en la navegación identificando los diferentes elementos por voz. Antes de realizar los ajustes, no se podía reconocer muchos de los elementos ya que no tenían descripciones asignadas ni relación entre labels y campos de texto editables, entre otros. <br><br>

En la siguiente tabla puede encontrar un link de vídeos cargados en github con la visualización del antes y el después de la navegación asistida por voz para las diferentes pantallas de la aplicación.

<table>
  <tr>
    <th colspan="3">Talkback demo</th>
  </tr>
  <tr>
    <th>Pantalla</th>
    <th>Antes</th>
    <th>Después</th>
  </tr>
  <tr>
    <td>Home y menú</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204159709-be127bad-d1ea-4cfc-a61d-25279ecfd641.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204157678-fbf295aa-f02c-434e-b5fc-bc6108b35092.mp4">Ver</a></td>
  </tr>
  <tr>
    <td>Albúm: Lista y detalle</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204159711-54c99c30-8ea7-4846-8b78-8de281512e46.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204158201-02ca48f4-0dc8-4b2d-9362-b3df2093bd88.mp4">Ver</a></td>
  </tr>
  <tr>
    <td>Albúm: Crear</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204159781-a3dd9f98-27f9-475f-8570-6f1178b437c5.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204158535-5b17df6f-6054-4cfa-88fb-7f59736bd3ae.mp4">Ver</a></td>
  </tr>
  <tr>
    <td>Artista: Lista y detalle</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204159836-c527432d-166d-4bc5-8a79-f74d72348f35.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204158719-69443bae-edf0-42cf-8963-854acd2996ec.mp4">Ver</a></td>
  </tr>
  <tr>
    <td>Coleccionista: Lista y detalle</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204160035-16e46984-45cd-46b6-9e51-cf9fd4a42cd5.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204158899-7ab8e48e-0962-459e-86a9-f826ce29ab03.mp4">Ver</a></td>
  </tr>
  <tr>
    <td>Coleccionista: Crear</td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204160080-cf8e51cd-6a15-496e-8d8a-3eca0ae90a89.mp4">Ver</a></td>
    <td><a href="https://user-images.githubusercontent.com/16799843/204159151-b5fa32bb-557d-43b6-a962-65a5de8c5e09.mp4">Ver</a></td>
  </tr>
</table>