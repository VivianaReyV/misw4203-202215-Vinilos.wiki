# Resultados obtenidos en el Sprint 1 de la implementación de pruebas planteada en la [Estrategia de Pruebas](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/Estrategia-de-Pruebas)

## Evidencias de las pruebas manuales
https://uniandes-my.sharepoint.com/:f:/g/personal/lc_lopezs12_uniandes_edu_co/EpYqKYbvahVPjY5UzP53BIUB_BQS-eUkvvU_uISOPb39CA?e=xbByfi

### [HU03 Consultar catálogo de albumes](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU03)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista de la lista de catálogos, verificar su visualización. **(Exitoso)**
2. Verificar que el botón crear álbum exista en la vista del catálogo de albumes **(Exitoso)**
3. Verificar que se muestre el item de álbum en el menú **(Exitoso)**

##### Evidencias:

Escenario 1: <br>
![image](https://user-images.githubusercontent.com/98656882/200153064-6a46c857-aa5a-4ff4-9827-2082addfc149.png)
<br>
Emulador: <br>
![image](https://user-images.githubusercontent.com/98656882/200153119-f92ad712-351a-486a-9651-a81bfe42e755.png)

Escenario 2: <br>
![image](https://user-images.githubusercontent.com/98656882/200154401-ad3b8435-0b64-405b-b362-1ea3ee2c1f66.png)
<br>
Emulador: <br>
![image](https://user-images.githubusercontent.com/98656882/200154355-eab533e5-550b-4ff7-bf71-a2a00f71d91e.png)

#### Pruebas manuales
1. Verificación del ordenamiento de la lista, dependiendo de la creación del álbum para validar.
2. Verificar que existan los items de la lista y sus detalles 
3. Verificar que se muestre la imagen de portada en un item

### [HU01 Crear un álbum](https://github.com/VivianaReyV/misw4203-202215-Vinilos/wiki/HU01)

#### Pruebas automatizadas con Espresso (Apis de automatización)
1. Navegación hasta la vista "crear álbum". **(Exitoso)**
2. Crear un álbum con los campos correctos y verificar que sea creado. **(Exitoso)**
3. Intentar crear un álbum sin nombre. **(Exitoso)**
4. Intentar crear un álbum sin descripción. **(Exitoso)**
5. Intentar crear un álbum sin fecha de lanzamiento. **(Exitoso)**
6. Intentar crear un álbum con formato invalido de fecha de lanzamiento. **(Exitoso)**
7. Intentar crear un álbum sin portada. **(Exitoso)**

##### Evidencias:

Escenario 1: <br>
![image](https://user-images.githubusercontent.com/98656882/200153590-81ff8c8c-2ee8-4c4b-8305-0637e8d963d3.png)
<br>
Emulador: <br>
![image](https://user-images.githubusercontent.com/98656882/200153119-f92ad712-351a-486a-9651-a81bfe42e755.png)

Escenario 2: <br>
![image](https://user-images.githubusercontent.com/98656882/200154341-45a4277a-0eb7-4574-9928-893333941ec3.png)
<br>
Emulador: <br>
![image](https://user-images.githubusercontent.com/98656882/200154355-eab533e5-550b-4ff7-bf71-a2a00f71d91e.png)

#### Pruebas manuales
1. Crear un álbum con los campos correctos y verificar que sea creado y aparezca en la lista de álbumes.
2. Verificar que la opción decir atrás funcione antes de llenar el formulario.
3. Crear un álbum con los campos correctos cambiando el genero del álbum.
4. Crear un álbum con los campos correctos cambiando el discografía del álbum.
5. Crear un álbum con los campos correctos y una imagen de portada valida, verificando que aparezca en la lista de álbumes
6. Crear un álbum con los campos correctos y una imagen de portada invalida, verificando que aparezca en la lista de álbumes la imagen por defecto
