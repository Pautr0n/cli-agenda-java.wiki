# Persistencia y acceso a datos

La arquitectura de acceso a datos se basa en:

- **GenericDAO** (interface genérica)
- **DAOFactory** (selección de infraestructura)
- **Adaptadores DAO por tecnología**
- **Repositorios que trabajan con DAOs**

---

# 🏗 Componentes principales

### 1. GenericDAO  
`common/dao/GenericDAO.java`

Define las operaciones CRUD genéricas.

---

### 2. DAOFactory  
`common/factory/DAOFactory.java`

Clase abstracta que devuelve la implementación DAO adecuada según tecnología:

- MemoryDAOFactory  
- MongoDBDAOFactory  
- MySQLDAOFactory

---

# 🔌 Infraestructura disponible

### 🟩 Memoria
`infrastructure/memory/dao/MemoryTaskDAOAdapter.java`  
`infrastructure/memory/factory/MemoryDAOFactory.java`

### 🟦 MongoDB
`MongoDBTaskDAOAdapter`  
`MongoDBDAOFactory`

### 🟥 MySQL
`MySQLTaskDAOAdapter`  
`DBConnection`  
`MySQLDAOFactory`

---

# 🔄 Flujo de persistencia

```
Service → Repository → DAO → Infraestructura
```

---

# 🧪 Ejemplo Task + Memory

El usuario puede usar memoria sin base de datos real, ideal para testing.

```
DAOFactory factory = new MemoryDAOFactory();
TaskDAO dao = factory.getTaskDAO();
```
