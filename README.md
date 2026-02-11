# Gestor de Tableros Kanban
---
## Descripción

Se trata de una aplicación web desarrollada en **ASP.NET MVC** que permite gestionar tableros Kanban para optimizar el flujo de trabajo en una empresa.

## Autenticación
* Solo los usuarios que se hayan logueado tienen acceso al sistema.
* Los usuarios tendrán acceso a las vistas de acuerdo a los permisos según su rol y otras consideraciones (como en el caso de la asignación de tareas).
* Alguien no logueado solo puede acceder a la vista del formulario de logueo. Si intenta acceder a otra vista se lo redirecciona a la página de error.

## Autorización (roles)

### 1_ Administrador
###### 1. Puede acceder a la lista de usuarios registrados en el sistema.
###### 2. Puede crear, modificar y/o eliminar usuarios.
###### 3. Tiene acceso a la lista de todos los tableros de todos los usuarios.
###### 4. Puede crear, modificar y/o eliminar cualquier tablero.
###### 5. Tiene acceso a la lista de tareas de todos los tableros.
###### 6. Puede crear, modificar y/o eliminar cualquier tarea.

### 2_ Operador
###### 1. No tiene acceso a los usuarios registrados en el sistema y no puede crearlos, modificarlos ni eliminarlos.
###### 2. Tiene acceso a la lista de todos los tableros que haya creado y tableros en los que exista alguna tarea que le fue asignada.
###### 3. Puede crear tableros y modificar o eliminar cualquier tablero que haya creado.
###### 4. Tiene acceso a la lista de tareas de todos los tableros que haya creado y de los tableros en los que exista alguna tarea que le fue asignada.
###### 5. Respecto a las acciones disponibles en cada tarea:
* Puede crear tareas.
* Puede ver la información de cualquier tarea.
* Puede modificar las tareas de los tableros que haya creado y las tareas que tenga asignadas.
* Puede eliminar las tareas de los tableros que haya creado.

#### En caso de intentar acceder a una vista a la que no está autorizado, el usuario será redireccionado a la página de error.

## Otras características
* Solo un usuario administrador o el propietario de un tablero puede modificar el usuario asignado a una tarea.
* Un tablero solo puede ser eliminado si no contiene ninguna tarea.
* Un usuario solo puede ser eliminado si no es propietario de ningún tablero y si no es usuario asignado de ninguna tarea.
* El logo ![image](https://github.com/user-attachments/assets/f1cf3700-956e-41f2-8cdf-be9bf85ba1c3) redirige al formulario de logueo si el usuario no inició sesión, y a la lista de tableros si ya inició sesión.

## Acceso de prueba

- **Usuario:** admin
- **Contraseña:** admin

![Descripción de la imagen](https://github.com/TallerDeLenguajes2/tl2-proyecto-2024-andrevvt7/blob/main/SistemaKanban.png)

## Tecnologías y recursos utilizados

- **ASP.NET MVC** para la estructura del proyecto.
- **Microsoft.Data.SQLite** para la gestión de la base de datos.
- **SQLiteStudio** para la creación de la base de datos.
- **Bootstrap** para la interfaz responsiva.
- **.NET 8.0** como framework de desarrollo.
- **Visual Studio Code** para el desarrollo del proyecto.
- **draw.io** para crear el diagrama del sitio.

## Documentación adicional

- [Documentación oficial de ASP.NET MVC](https://learn.microsoft.com/en-us/aspnet/mvc/overview/getting-started/introduction)
- [Bootstrap](https://getbootstrap.com)
- [draw.io](https://www.drawio.com/)

---
