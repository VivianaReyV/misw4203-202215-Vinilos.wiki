### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|feat/base/id o descripción   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. El estándar para la creación de ramas de feature es feat/rama base (ej: main)/id de la hu o descripción |

### Flujo - GitFlow:
---
![image](https://user-images.githubusercontent.com/16799843/185771005-71d44228-3fbd-4724-99cd-0cf26f23b48e.png)

### Automatización (Actions):
---
Se han configurado [actions de github](https://github.com/VivianaReyV/misw4203-202215-Vinilos/actions) con el fin de actualizar entre algunos estados de las tareas de forma automática. Para esto, el proceso de trabajo del equipo es: <br>
1. Se crea un issue: Automáticamente esté será asignado al proyecto **VinilosDevelopment** en la columna **Todo**. <br>
2. El equipo asigna la tarea (issue) y lo mueve de forma manual entre las columnas **Diseño, Implementación, Integración** de acuerdo al tipo de tarea y estado. <br>
3. El desarrollador a cargo sigue el flujo de GitFlow hasta crear un pull request con el código necesario para cerrar la tarea. <br>
4. Al crear un PR, la tarea se actualizará automáticamente al estado Pruebas (Code review). Es importante que el título y descripción del PR se relacione al issue (ej: fixes #40).
5. El PR se aprueba por al menos dos personas y se hace merge. Al hacer merge el issue se moverá a **Done** de forma automática.

> **_NOTA:_** Las palabras clave disponibles son `close, closes, closed, fix, fixes, fixed, resolve, resolves, resolved`.

<img width="946" alt="Screen Shot 2022-10-30 at 4 59 44 PM" src="https://user-images.githubusercontent.com/16799843/198903547-7bfe6511-49be-4c3f-989f-7273d0408225.png">
