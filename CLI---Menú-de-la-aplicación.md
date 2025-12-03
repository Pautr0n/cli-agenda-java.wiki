# Sistema de Menús (CLI)

El sistema de menús permite al usuario interactuar con la agenda desde
la línea de comandos.\
La lógica de impresión de menús y resultados se centraliza en la clase:

``` java
common.utils.PrintMenus
```

Desde aquí se generan: - El **menú principal** - El **menú de tareas** -
El **menú de notas** - Menús internos de listado y actualización -
Impresiones de detalle, listados y mensajes de confirmación

> Nota: la navegación (lectura de opción, bucles, llamadas a servicios,
> etc.) se gestiona desde las clases de menú/controlador, mientras que
> `PrintMenus` se encarga únicamente de mostrar la información por
> consola.

------------------------------------------------------------------------

## 🧭 Menú principal

El menú principal se muestra mediante el método `printMainMenu()`:

``` text
 ||#############################
 ||#                           #
 ||#        YYYY-MM-DD         #
 ||#  ***     AGENDA    ***    #
 ||#                           #
 ||#     Elige una opción:     #
 ||#   1. Gestionar tareas     #
 ||#   2. Gestionar notas      #
 ||#   3. Gestionar eventos    #
 ||#   0. Salir                #
```

### Opciones principales

-   **1. Gestionar tareas** → redirige al submenú de tareas\
-   **2. Gestionar notas** → redirige al submenú de notas\
-   **3. Gestionar eventos** → redirige al submenú de eventos\
-   **0. Salir** → termina la aplicación

------------------------------------------------------------------------

## 🟦 Submenú de tareas

``` text
***** MENÚ DE TAREAS ****
1. Crear tarea
2. Listar tareas
3. Ver tarea por ID
4. Marcar tarea como completada
5. Actualizar tarea
6. Eliminar tarea
0. Volver
```

### Operaciones disponibles

1.  **Crear tarea**
    -   Muestra resumen con ID, título, contenido, fecha límite,
        prioridad y estado.
2.  **Listar tareas**
    -   Todas, pendientes o completadas.
3.  **Ver tarea por ID**
    -   Muestra el detalle completo de la tarea.
4.  **Marcar tarea como completada**
    -   Cambia el estado de la tarea.
5.  **Actualizar tarea**
    -   Permite modificar título, contenido, fecha o prioridad.
6.  **Eliminar tarea**
    -   Elimina la tarea por ID.
7.  **Volver**
    -   Regresa al menú principal.

------------------------------------------------------------------------

## 🟨 Submenú de notas

``` text
***** MENÚ DE NOTAS ****
1. Crear nota
2. Listar notas
3. Ver nota por ID
4. Actualizar nota
5. Eliminar nota
0. Volver
```

### Operaciones disponibles

1.  **Crear nota**
2.  **Listar notas**
3.  **Ver nota por ID**
4.  **Actualizar nota**
5.  **Eliminar nota**
6.  **Volver**

------------------------------------------------------------------------

## 🟥 Menú de eventos

Se accede desde el menú principal mediante la opción **3. Gestionar
eventos**.\
Incluye operaciones de crear, listar, actualizar y eliminar eventos
mediante `EventService`.

------------------------------------------------------------------------

## 🔁 Flujo general

``` text
Menú Principal
   ↓
Submenú
   ↓
Servicio correspondiente
   ↓
Repositorio / DAO
   ↓
Base de datos SQL (Docker)
   ↓
PrintMenus
```

------------------------------------------------------------------------

## 🎯 Objetivo del diseño de menús

-   Interfaz clara y guiada por consola\
-   Separación entre impresión y lógica de negocio\
-   Extensibilidad a nuevas funcionalidades\
-   Experiencia de usuario homogénea

