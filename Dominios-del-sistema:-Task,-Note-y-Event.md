# Dominio del Proyecto

El dominio define los **modelos de negocio** y su **lógica inmediata**,
organizados por *features* (task, note, event).\
Cada dominio cuenta con su propio **modelo**, **repositorio** y
**servicio**, manteniendo las entidades **independientes entre sí**.

------------------------------------------------------------------------

## 🟦 Task (implementado)

### Modelo

`task/model/Task.java`

### Atributos principales

-   `id`
-   `title` (String)
-   `content` (String)
-   `expirationDate` (String / Date)
-   `priority` (valor por defecto si no se especifica)
-   `doneStatus`

### Repositorio

`task/repository/TaskRepository.java`

### Servicio

`task/service/TaskService.java`

El dominio **Task** permite: - Crear tareas - Listar tareas - Listar
tareas pendientes y completadas - Obtener tareas por ID - Actualizar
tareas - Marcar tareas como completadas - Eliminar tareas

------------------------------------------------------------------------

## 🟨 Note (implementado)

### Estructura

    note/model/
    note/repository/
    note/service/
    note/dto/
    note/mapper/

### Modelo

`note/model/Note.java`

### Atributos principales

-   `id`
-   `title`
-   `content`
-   `creationDate`

### Repositorio

`note/repository/NoteRepository.java`

### Servicio

`note/service/NoteService.java`

El dominio **Note** permite: - Crear notas - Listar notas - Obtener
notas por ID - Actualizar notas - Eliminar notas

------------------------------------------------------------------------

## 🟥 Event (implementado)

### Estructura

    event/model/
    event/repository/
    event/service/
    event/dto/
    event/mapper/

### Modelo

`event/model/Event.java`

### Atributos principales

-   `id`
-   `title`
-   `description`
-   `date`
-   `location`

### Repositorio

`event/repository/EventRepository.java`

### Servicio

`event/service/EventService.java`

El dominio **Event** permite: - Crear eventos - Listar eventos - Obtener
eventos por ID - Actualizar eventos - Eliminar eventos - Listar próximos
eventos

------------------------------------------------------------------------

## 🔁 Relación entre los dominios

-   Las entidades **Task**, **Note** y **Event** son **independientes
    entre sí**.
-   Cada dominio dispone de su propio:
    -   Modelo
    -   Repositorio
    -   Servicio
    -   DAO (a través de Factory)
-   No existen dependencias directas entre dominios.
-   Todos los dominios comparten la **misma infraestructura de
    persistencia SQL**.

------------------------------------------------------------------------

Este diseño garantiza: - Alta cohesión dentro de cada dominio - Bajo
acoplamiento entre dominios - Facilidad de mantenimiento - Escalabilidad
del sistema
