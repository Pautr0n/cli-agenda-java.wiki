
# Uso de la Aplicación (CLI Agenda Java)

Esta sección explica cómo utilizar la aplicación **CLI Agenda Java**,
incluyendo la ejecución del programa y la gestión del entorno de base de
datos con Docker.

------------------------------------------------------------------------

## ▶️ Ejecución del programa

Una vez compilado el proyecto, desde la raíz del repositorio:

``` bash
mvn clean package
java -jar target/cli-agenda-java.jar
```

------------------------------------------------------------------------

## 📌 Menú principal

Al iniciar la aplicación se muestra el siguiente menú:

``` text
===== AGENDA =====

1. Gestionar tareas
2. Gestionar notas
3. Gestionar eventos
0. Salir
```

Desde aquí el usuario accede a cada uno de los módulos.

------------------------------------------------------------------------

## ✏️ Gestión de tareas

### Crear una tarea

El usuario introduce: - Título - Contenido - Fecha de expiración -
Prioridad (`LOW`, `MEDIUM`, `HIGH`)

Al crearse, se muestra un resumen de la tarea generada.

------------------------------------------------------------------------

### Listar tareas

Se permite listar: - Todas - Pendientes - Completadas

Ejemplo de salida:

``` text
ID: 1 | Comprar pan | Prioridad: LOW | Estado: NOT_DONE
ID: 2 | Cita dentista | Prioridad: HIGH | Estado: DONE
```

------------------------------------------------------------------------

### Ver, actualizar y eliminar tareas

Desde el submenú de tareas se permite: - Ver una tarea por ID -
Actualizar título, contenido, fecha o prioridad - Marcar una tarea como
completada - Eliminar una tarea

------------------------------------------------------------------------

## 📝 Gestión de notas

Desde el submenú de notas se puede: - Crear una nota - Listar todas las
notas - Ver una nota por ID - Actualizar una nota - Eliminar una nota

Cada nota incluye: - Título - Contenido - Fecha de creación automática

------------------------------------------------------------------------

## 📅 Gestión de eventos

Desde el submenú de eventos se puede: - Crear eventos - Listar eventos -
Ver eventos por ID - Actualizar eventos - Eliminar eventos - Listar
próximos eventos

------------------------------------------------------------------------

## 🐳 Guía rápida para gestionar el entorno MySQL con Docker

### 📁 Requisitos

-   El archivo `docker-compose.yml` debe estar en la raíz del proyecto.
-   Tener instalado **Docker Desktop**.
-   Disponer de Docker en ejecución.

------------------------------------------------------------------------

### ▶️ Crear e iniciar el servicio por primera vez

``` bash
docker compose up --build
```

------------------------------------------------------------------------

### ⏹️ Detener el servicio

``` bash
docker compose down
```

------------------------------------------------------------------------

## 💈 Para quienes ya tengan el contenedor creado

### ▶️ Iniciar el servicio

``` bash
docker start name_BBDD-mysql
```

### ⏹️ Detener el servicio

``` bash
docker compose stop
```

------------------------------------------------------------------------

### 🧹 Eliminar todos los contenedores y volúmenes (incluye datos)

⚠️ **Advertencia:** Esto elimina definitivamente la base de datos y los
datos almacenados en tu ordenador.

``` bash
docker compose down -v
```

------------------------------------------------------------------------

Esta guía permite ejecutar el proyecto tanto en modo local como
conectado a la base de datos en Docker.
