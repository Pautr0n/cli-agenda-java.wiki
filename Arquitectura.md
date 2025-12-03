# Arquitectura del Proyecto

El proyecto sigue una **arquitectura en capas**, organizada además por
**features** (task, note, event), con una clara separación de
responsabilidades entre:

-   Presentación (CLI)
-   Lógica de negocio (Services)
-   Acceso a datos (Repositories / DAOs)
-   Infraestructura (SQL en Docker)

El núcleo del sistema **no depende directamente de la infraestructura**,
y la creación de los repositorios se realiza mediante **fábricas
(Factory)**.

------------------------------------------------------------------------

## 🗂 Estructura del Proyecto

    src/main/java/
     ├── application/          ← Punto de entrada (MainApp)
     │
     ├── common/               ← Código compartido
     │     ├── dao/            ← Interfaces genéricas DAO
     │     ├── exception/      ← Excepciones comunes
     │     ├── factory/        ← Fábricas de DAOs
     │     ├── repository/    ← Repositorios genéricos
     │     └── utils/          ← Utilidades compartidas
     │
     ├── menu/                 ← Menús de la aplicación CLI
     │     ├── MainMenu
     │     ├── TaskMenu
     │     ├── EventMenu
     │     └── NoteMenu
     │
     ├── task/                 ← Feature de tareas
     │     ├── dto/
     │     ├── enums/
     │     ├── mapper/
     │     ├── model/
     │     ├── repository/
     │     └── service/
     │
     ├── note/                 ← Feature de notas
     │     ├── dto/
     │     ├── mapper/
     │     ├── model/
     │     ├── repository/
     │     └── service/
     │
     ├── event/                ← Feature de eventos
     │     ├── dto/
     │     ├── mapper/
     │     ├── model/
     │     ├── repository/
     │     └── service/
     │
     └── infrastructure/       ← Implementaciones de persistencia
           ├── memory/         ← Implementación en memoria (estructural)
           ├── mongodb/        ← Implementación MongoDB (no usada en versión final)
           └── sql/            ← Implementación SQL (usada en producción)
                 ├── connection/
                 ├── dao/
                 └── factory/

------------------------------------------------------------------------

## 🔄 Flujo General de la Aplicación

    Usuario → Menús CLI → Servicios → Repositorios → DAOs → Base de Datos (SQL en Docker)

Este flujo garantiza: - Separación entre interfaz y lógica de negocio -
Acceso a datos desacoplado - Fácil mantenimiento y escalabilidad

------------------------------------------------------------------------

## 🧱 Enfoque de Diseño

-   **Arquitectura en capas**
-   **Organización por features** (task, note, event)
-   Uso de **Factory** para crear los repositorios según el tipo de
    persistencia
-   Uso de **Observer** en la gestión de eventos
-   Repositorios por entidad
-   Servicios con lógica de negocio independiente de la persistencia
-   Infraestructura desacoplada de la lógica principal

------------------------------------------------------------------------

## 💾 Persistencia

En la versión final del proyecto:

-   La persistencia se realiza exclusivamente mediante **base de datos
    SQL**
-   La base de datos se ejecuta en un **contenedor Docker**
-   La creación de tablas y carga de datos se realiza mediante **scripts
    de inicialización**
-   La configuración de la conexión se gestiona mediante ficheros de
    propiedades

------------------------------------------------------------------------

## 🎯 Ventajas de la Arquitectura

-   Alta **mantenibilidad**
-   Fácil **escalabilidad**
-   Posibilidad de cambiar la infraestructura sin afectar al dominio
-   Claridad en la separación de responsabilidades
-   Preparado para futuras extensiones (API, interfaz gráfica, etc.)
