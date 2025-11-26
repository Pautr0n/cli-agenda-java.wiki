
Este documento explica de forma sencilla la estructura que hemos definido para manejar el acceso a datos en nuestro proyecto. El objetivo es que cualquier miembro del equipo, aunque no haya trabajado directamente en esta parte, pueda comprender **cómo se comunican las capas** y **por qué hemos creado cada clase**.

---

## 🔄 Proceso de comunicación entre Service, Repository y DAO

La comunicación fluye en **capas**:

```plaintext
Service  →  Repository  →  DAO  →  Base de datos (SQL, Mongo, Memoria)
```

- **Service**  
  - Contiene la lógica de negocio.  
  - Ejemplo: `TaskService.addTask("Título", "Contenido", "2025-12-01", PriorityType.HIGH)`  
  - No sabe cómo se guardan los datos, solo pide al `Repository` que lo haga.

- **Repository**  
  - Actúa como intermediario entre el `Service` y el `DAO`.  
  - Se asegura de que las operaciones de datos se manejen de forma consistente.  
  - Ejemplo: `TaskRepository.add(task)` llama internamente a `taskDAO.insert(task)`.

- **DAO (Data Access Object)**  
  - Es la clase que realmente habla con la base de datos.  
  - Ejemplo:  
    - `MySQLTaskDAOAdapter` ejecuta sentencias SQL con JDBC.  
    - `MongoDBTaskDAOAdapter` usa el driver de MongoDB.  
    - `MemoryTaskDAOAdapter` guarda los datos en un `Map` en memoria.

---

## 🧩 Por qué hemos creado `GenericDAO` y la clase abstracta `EntityRepository`

- **`GenericDAO<T>`**  
  - Es una **interfaz genérica** que define las operaciones básicas de cualquier entidad (`insert`, `findById`, `findAll`, `update`, `delete`).  
  - Ejemplo:  
    - `GenericDAO<Task>` → para tareas.  
    - `GenericDAO<Event>` → para eventos.  
    - `GenericDAO<Note>` → para notas.  
  - Ventaja: todas las entidades comparten la misma forma de acceder a datos, aunque la implementación cambie.

- **`EntityRepository<T>` (abstracta)**  
  - Encapsula la lógica común de los repositorios (CRUD y manejo de excepciones).  
  - Evita duplicar código en cada repositorio.  
  - Ejemplo:  
    - `TaskRepository` hereda de `EntityRepository<Task>` y añade métodos específicos como `findByPriority`.  
    - `EventRepository` hereda de `EntityRepository<Event>` y puede añadir búsquedas por fecha.  
    - `NoteRepository` hereda de `EntityRepository<Note>` y puede añadir filtros por etiquetas.

👉 Con esto conseguimos **reutilización, consistencia y extensibilidad**.

---

## 🏭 Por qué la clase abstracta `DAOFactory` y el uso del patrón Factory

- **Problema**: necesitamos cambiar fácilmente entre distintos tipos de almacenamiento (SQL, MongoDB, Memoria).  
- **Solución**: usamos el **Patrón Factory**.

- **`DAOFactory` (abstracta)**  
  - Define el contrato para obtener un DAO de cada entidad.  
  - Ejemplo: `getTaskDAO()` devuelve un `GenericDAO<Task>`.

- **Implementaciones concretas**:  
  - `MySQLDAOFactory` → devuelve DAOs que usan SQL.  
  - `MongoDBDAOFactory` → devuelve DAOs que usan MongoDB.  
  - `MemoryDAOFactory` → devuelve DAOs que guardan en memoria.  

Ejemplo de uso:

```java
DAOFactory factory = new MySQLDAOFactory(connection);
TaskRepository repo = new TaskRepository(factory.getTaskDAO());
TaskService service = new TaskService(repo);
```

👉 Si mañana queremos usar MongoDB, solo cambiamos:

```java
DAOFactory factory = new MongoDBDAOFactory(database);
```

El resto del código sigue igual.  
Esto nos da **flexibilidad y desacoplamiento**.

---

## ⚠️ Por qué la Excepción personalizada `DataAccessException`

- **Problema**: cada tecnología lanza excepciones distintas (`SQLException`, `MongoException`, etc.).  
- **Solución**: creamos una excepción propia: `DataAccessException`.  

- **Ventajas**:  
  - El `Service` y el `Repository` solo manejan **una excepción común**, sin importar si viene de SQL, Mongo o Memoria.  
  - Los mensajes de error pueden ser más claros y orientados al negocio.  
  - Ejemplo:  
    - En `MySQLTaskDAOAdapter`:  
      ```java
      catch (SQLException e) {
          throw new DataAccessException("Error inserting task", e);
      }
      ```
    - En `MongoDBTaskDAOAdapter`:  
      ```java
      catch (MongoException e) {
          throw new DataAccessException("Error inserting task in MongoDB", e);
      }
      ```

👉 Esto garantiza **consistencia en el manejo de errores** en toda la aplicación.

---

# ✅ Conclusión

- **Service → Repository → DAO**: separación clara de responsabilidades.  
- **GenericDAO + EntityRepository**: código reutilizable y extensible para cualquier entidad.  
- **DAOFactory + Patrón Factory**: flexibilidad para cambiar entre SQL, MongoDB o Memoria sin tocar la lógica de negocio.  
- **DataAccessException**: manejo uniforme de errores, independientemente de la tecnología usada.  

Con esta estructura conseguimos un sistema **limpio, mantenible y escalable**, donde cada capa sabe exactamente cuál es su responsabilidad y podemos evolucionar el proyecto sin romper el resto.

---

# 📐 Diagrama UML de la Arquitectura de Persistencia

```plaintext
                +-------------------+
                |     Service       |
                |-------------------|
                | + lógica negocio  |
                | + usa Repository  |
                +---------+---------+
                          |
                          v
                +-------------------+
                |   Repository<T>   |  (ej: TaskRepository)
                |-------------------|
                | + CRUD genérico   |
                | + métodos extra   |
                |   específicos     |
                +---------+---------+
                          |
                          v
                +-------------------+
                |   EntityRepository|
                |   <abstract>      |
                |-------------------|
                | + add(T)          |
                | + getById(int)    |
                | + getAll()        |
                | + update(T)       |
                | + remove(int)     |
                +---------+---------+
                          |
                          v
                +-------------------+
                |   GenericDAO<T>   |
                |   <interface>     |
                |-------------------|
                | + insert(T)       |
                | + findById(int)   |
                | + findAll()       |
                | + update(T)       |
                | + delete(int)     |
                +---------+---------+
                          |
          -----------------------------------------
          |                   |                   |
          v                   v                   v
+------------------+  +------------------+  +------------------+
| MySQLTaskDAO     |  | MongoDBTaskDAO   |  | MemoryTaskDAO    |
| Adapter          |  | Adapter          |  | Adapter          |
|------------------|  |------------------|  |------------------|
| JDBC + SQL       |  | Driver MongoDB   |  | Map<Integer,Task>|
+------------------+  +------------------+  +------------------+

```

---

## 🏭 Factorías de DAO

```plaintext
                +-------------------+
                |   DAOFactory      | <abstract>
                |-------------------|
                | + getTaskDAO()    |
                | + getEventDAO()   |
                | + getNoteDAO()    |
                +---------+---------+
                          |
          -----------------------------------------
          |                   |                   |
          v                   v                   v
+------------------+  +------------------+  +------------------+
| MySQLDAOFactory  |  | MongoDBDAOFactory|  | MemoryDAOFactory |
|------------------|  |------------------|  |------------------|
| devuelve DAOs    |  | devuelve DAOs    |  | devuelve DAOs    |
| SQL              |  | MongoDB          |  | en memoria       |
+------------------+  +------------------+  +------------------+
```

---

## ⚠️ Manejo de Excepciones

```plaintext
DAO (SQL/Mongo/Memory)
        |
        v
+-------------------+
| DataAccessException|
|-------------------|
| + mensaje claro   |
| + causa original  |
+-------------------+
        |
        v
Repository / Service
```

---

# ✅ Resumen visual

- **Service**: lógica de negocio.  
- **Repository**: intermediario, hereda de `EntityRepository`.  
- **EntityRepository**: CRUD genérico y manejo uniforme de excepciones.  
- **GenericDAO**: interfaz común para acceso a datos.  
- **DAO Adapters**: implementaciones concretas (SQL, Mongo, Memoria).  
- **DAOFactory**: patrón Factory para elegir la tecnología de persistencia.  
- **DataAccessException**: excepción personalizada para unificar errores.

---

Arquitectura de Persistencia - Diseño Limpio y Escalable con DAO, Repository y Factory.md
