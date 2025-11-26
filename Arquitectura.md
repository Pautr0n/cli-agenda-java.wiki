# Arquitectura del proyecto

El proyecto sigue una arquitectura modular basada en separación de responsabilidades.

```
/app
    Main.java

/controller
    MenuController.java
    (Controla el menú principal y la interacción con el usuario)

/model
    Tarea.java
    Nota.java
    Evento.java

/service
    TareaService.java
    NotaService.java
    EventoService.java

/repository
    TareaRepository.java
    NotaRepository.java
    EventoRepository.java

/persistence
    FilePersistence.java   ← Gestiona lectura y escritura en fichero
```

---

## Descripción de cada capa

### **app**
Punto de entrada del programa (`Main`).

### **controller**
Gestiona la interacción con el usuario:
- muestra menús
- recibe su elección
- llama al service correspondiente

### **model**
Clases que representan los tipos principales de datos: Tarea, Nota y Evento.

### **service**
Lógica de negocio: crear, editar, listar, eliminar.

### **repository**
Almacena los elementos en memoria durante la ejecución.

### **persistence**
Guarda y carga los datos en un fichero.
