
## El dominio define los modelos y su lógica inmediata.

---

# 🟦 Task (implementado)

### Modelo:  
`task/model/Task.java`

### Atributos:

- `id`
- `title`
- `description`
- `priority` (enum `PriorityType`)
- `done` (enum `DoneType`)

### Repositorio:  
`task/repository/TaskRepository.java`

### Servicio:  
`task/service/TaskService.java`

---

# 🟨 Note (pendiente)

El dominio `note` tiene la estructura preparada:

```
note/model/
note/repository/
note/service/
```

### Modelo previsto:

- `id`
- `title`
- `content`

---

# 🟥 Event (pendiente)

Estructura preparada:

```
event/model/
event/repository/
event/service/
```

### Modelo previsto:

- `id`
- `title`
- `description`
- `date`
- `location`

---

# 🔁 Relación entre los dominios

Las entidades son independientes.  
Cada una tiene su propio repositorio, servicio y DAO.
