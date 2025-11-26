# Guía de uso

Esta sección explica cómo utilizar la aplicación cuando el menú y la aplicación principal estén implementados.

---

## ▶️ Ejecución del programa

Una vez implementado el `Main` en el paquete `application`:

```bash
java -jar cli-agenda-java.jar
```

---

## 📌 Menú principal previsto

```
==== AGENDA ====

1. Tareas
2. Notas
3. Eventos
0. Salir
```

---

## ✏️ Gestión de tareas (ejemplo implementado)

### Crear una tarea:

- Título  
- Descripción  
- Prioridad (`LOW`, `MEDIUM`, `HIGH`)  
- Estado (`DONE`, `NOT_DONE`)  

### Listar tareas:

```
ID: 1 | Comprar pan | Descripción | Prioridad: LOW | Estado: NOT_DONE
ID: 2 | Cita dentista |Descripción | Prioridad: HIGH | Estado: DONE
```

### Editar tarea:

- Cambiar título
- Cambiar descripción
- Cambiar prioridad
- Cambiar estado

---

## 🗂 Persistencia seleccionable ( El equipo está valorando esta opción final)

El usuario podrá elegir la fuente de datos:

- Memoria  
- MongoDB  
- MySQL  

Cambiando la fábrica activa en ejecución.
