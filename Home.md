# CLI-Agenda-Java

Bienvenido a la Wiki del proyecto **CLI Agenda Java**.  
Este proyecto consiste en una **aplicación de agenda por consola desarrollada en Java 21**, que permite gestionar:

- **Tareas**
- **Notas**
- **Eventos**

La aplicación está diseñada con una **arquitectura en capas**, organizada además por **features**, con persistencia en **base de datos SQL ejecutándose en Docker** y con soporte de **testing mediante JUnit 5**.

---

## 🧩 Estado actual del proyecto

✅ **Proyecto finalizado**  
Todas las funcionalidades principales se encuentran **implementadas y operativas**:

- Módulo **task** completamente funcional
- Módulo **note** completamente funcional
- Módulo **event** completamente funcional
- Persistencia en **base de datos SQL**
- Inicialización automática de la base de datos mediante scripts
- Ejecución mediante **Docker**
- Menú interactivo por consola (CLI)
- Testing con **JUnit 5**
- Proyecto gestionado con **Maven**

---

## 🎯 Objetivo del proyecto

El objetivo de este proyecto es crear una **agenda por línea de comandos** capaz de:

- Crear, listar, actualizar y eliminar **tareas**, **notas** y **eventos**  
- Marcar tareas como completadas  
- Listar tareas pendientes y completadas  
- Listar próximos eventos  
- Persistir todos los datos en una **base de datos SQL**
- Ejecutarse en un entorno **contenedorizado con Docker**
- Aplicar una estructura modular, mantenible y extensible

---

## 🏗 Enfoque de diseño

El proyecto se ha desarrollado siguiendo estos principios:

- **Arquitectura en capas**
- Organización por **features** (task, note, event)
- Separación entre:
  - Lógica de negocio
  - Acceso a datos
  - Presentación por consola
- Aplicación de patrones de diseño:
  - **Factory** (creación de repositorios)
  - **Observer** (gestión de eventos)
- Uso de **DTOs, Mappers y Repositorios**
- Gestión de dependencias con **Maven**

---

## 📚 Contenido de la Wiki

En esta Wiki encontrarás documentación detallada sobre:

- Arquitectura del proyecto
- Instalación y configuración
- Uso de la aplicación por consola (CLI)
- Persistencia y base de datos
- Patrones de diseño utilizados
- Testing
- Estructura del proyecto

---


