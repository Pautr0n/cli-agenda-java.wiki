# Arquitectura del proyecto

El proyecto sigue un diseño modular inspirado en **arquitectura limpia y hexagonal**.  
El núcleo del sistema (dominio) no depende de la infraestructura.  
El acceso a datos es intercambiable mediante adaptadores DAO.

---

# 🗂 Estructura del proyecto

```
src/main/java/
 ├── application/          ← Punto de entrada previsto (Main)
 │
 ├── common/               ← Código compartido
 │     ├── dao/            ← Interfaces genéricas DAO
 │     │     └── GenericDAO.java
 │     ├── exception/      ← Excepciones comunes
 │     │     └── DataAccessException.java
 │     ├── factory/        ← Fábricas abstractas de DAOs
 │     │     └── DAOFactory.java
 │     └── repository/     ← Repositorio genérico
 │           └── EntityRepository.java
 │
 ├── menu/                 ← Menú CLI (previsto)
 │     └── MenuController.java (pendiente)
 │
 ├── task/                 ← Dominio implementado
 │     ├── enums/
 │     │     ├── DoneType.java
 │     │     └── PriorityType.java
 │     ├── model/
 │     │     └── Task.java
 │     ├── repository/
 │     │     └── TaskRepository.java
 │     └── service/
 │           └── TaskService.java
 │
 ├── note/                 ← Dominio previsto
 │     ├── model/
 │     ├── repository/
 │     └── service/
 │
 ├── event/                ← Dominio previsto
 │     ├── model/
 │     ├── repository/
 │     └── service/
 │
 └── infrastructure/       ← Implementaciones concretas de persistencia
       ├── memory/
       │     ├── dao/
       │     │     └── MemoryTaskDAOAdapter.java
       │     └── factory/
       │           └── MemoryDAOFactory.java
       │
       ├── mongodb/
       │     ├── dao/
       │     │     └── MongoDBTaskDAOAdapter.java
       │     ├── factory/
       │     │     └── MongoDBDAOFactory.java
       │     └── connection/
       │           └── (Pendiente)
       │
       └── sql/
             ├── connection/
             │     └── DBConnection.java
             ├── dao/
             │     └── MySQLTaskDAOAdapter.java
             └── factory/
                   └── MySQLDAOFactory.java
```

---

# 🔄 Flujo general

```
Usuario → CLI (menu/) → Servicios (service/) → Repositorios → DAO → Infraestructura
```

---

# 🧱 Filosofía del proyecto

- **Dominio independiente de infraestructura**  
- **DAO + Factory Pattern** para desacoplar bases de datos  
- **Repositorios por entidad**  
- **Servicios con lógica de negocio real**  
- **Adaptadores por tecnología**:
  - Memoria
  - MongoDB
  - MySQL

