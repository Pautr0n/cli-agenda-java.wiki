# CLI / Menú de la aplicación

El paquete `menu/` contiene el sistema de menús que permite al usuario interactuar con la agenda desde la línea de comandos.

La arquitectura prevista se basa en:

- **Un menú principal**
- **Tres submenús**, uno para cada tipo de entidad:
  - Menú de tareas
  - Menú de notas
  - Menú de eventos

Actualmente el paquete existe pero está vacío, a la espera de implementar esta lógica.

---

# 🧭 Clase principal del menú

La clase prevista es:

```
menu/MenuController.java
```

o bien:

```
menu/Menu.java
```

El nombre exacto queda a elección del equipo, pero sus responsabilidades están claras:

### ✔ Responsabilidades del MenuController
- Mostrar el menú principal
- Leer la opción del usuario
- Redirigir al submenú correspondiente
- Mantener el flujo de la aplicación
- Llamar a los servicios (`TaskService`, `NoteService`, `EventService`)
- No contener lógica de negocio (solo interacción)

---

# 📋 Menú principal (diseño definitivo)

```
===== AGENDA =====

1. Gestionar tareas
2. Gestionar notas
3. Gestionar eventos
0. Salir
```

El menú principal **solo decide a qué submenú entrar**.

---

# 🟦 Submenú de tareas

```
===== TAREAS =====

1. Crear tarea
2. Listar tareas
3. Editar tarea
4. Eliminar tarea
0. Volver al menú principal
```

### Operaciones previstas:
- Crear una tarea mediante `TaskService`
- Mostrar todas las tareas almacenadas
- Editar propiedades: título, descripción, prioridad, estado
- Eliminar una tarea por ID

---

# 🟨 Submenú de notas

```
===== NOTAS =====

1. Crear nota
2. Listar notas
3. Editar nota
4. Eliminar nota
0. Volver al menú principal
```

### Cuando Note esté implementado:
- Gestionará el flujo usando `NoteService`

---

# 🟥 Submenú de eventos

```
===== EVENTOS =====

1. Crear evento
2. Listar eventos
3. Editar evento
4. Eliminar evento
0. Volver al menú principal
```

### Cuando Event esté implementado:
- Gestionará el flujo usando `EventService`

---

# 🔁 Flujo previsto de ejecución

```
Main (en application/)
    ↓
MenuController
    ↓
Submenú correspondiente
    ↓
Servicios (TaskService, NoteService, EventService)
    ↓
Repositorios
    ↓
DAO (dependiendo de la infraestructura activa)
```

---

# 🧱 Estado actual del menú

- El paquete `menu/` existe  
- El controlador aún no ha sido implementado  
- Esta documentación describe la estructura final que tendrá  

---

# 🚀 Objetivo del diseño

- Interfaz clara y simple para el usuario
- Tres flujos independientes según la entidad
- Controlador sin lógica de negocio (solo interacción)
- Arquitectura limpia y escalable
