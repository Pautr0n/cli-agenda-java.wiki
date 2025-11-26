
## El dominio define los modelos y su lógica inmediata.

---

# 🟦 Task (implementado)

### Modelo:  
`task/model/Task.java`

### Atributos:

1.titulo (String)
2.Contenido (String)
3.fecha expiracion (String)
4.prioridad. (si no se pone se genera por defecto)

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
