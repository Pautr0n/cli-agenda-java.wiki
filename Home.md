# CLI-Agenda-Java

Bienvenido a la Wiki del proyecto **cli-agenda-java**.  
Este proyecto forma parte de un sistema de agenda modular, extensible y multiplataforma, diseñado para funcionar en consola y permitir gestionar:

- Tareas  
- Notas  
- Eventos

El proyecto está basado en una arquitectura limpia dividida en capas de dominio, infraestructura y aplicación, con acceso a datos desacoplado mediante adaptadores y fábricas DAO.

---

## 📚 Índice

- [Arquitectura del proyecto](./Arquitectura)
- [Guía de uso](./Guia-de-uso)
- [Dominios: Task, Note y Event](./Dominios)
- [Persistencia y acceso a datos](./Persistencia)
- [CLI / Menú de la aplicación](./CLI)
- [Contribución](./Contribucion)

---

## 🧩 Estado actual del proyecto (Noviembre 2025)

- El módulo **task** está implementado (modelo, servicio, repositorio, DAO adapters).
- Los módulos **note** y **event** están definidos a nivel de estructura, y se implementarán igual que `task`.
- Existen adaptadores DAO para:
  - Memoria  
  - MongoDB  
  - MySQL  
- La capa `application/` y el menú (`menu/`) están preparados para recibir el Main y el controlador CLI.

---

## 🎯 Objetivo del proyecto

Crear una agenda por línea de comandos capaz de:

- Crear, listar, editar y borrar tareas, notas y eventos.  
- Cambiar la infraestructura de persistencia fácilmente (memoria, MongoDB o MySQL).  
- Trabajar con un menú interactivo que gestione todas las operaciones.  


