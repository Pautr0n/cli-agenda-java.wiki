
# Guía de uso -- CLI Agenda Java

Esta sección explica **cómo descargar, compilar y ejecutar el
proyecto**, así como la **gestión del entorno MySQL con Docker**.

------------------------------------------------------------------------

## 📥 Clonar el repositorio

Desde un terminal:

``` bash
git clone https://github.com/Pautr0n/cli-agenda-java.git
cd cli-agenda-java
```

------------------------------------------------------------------------

## ▶️ Ejecutar la aplicación en local

Una vez dentro del proyecto:

``` bash
mvn clean package
java -jar target/cli-agenda-java.jar
```

Esto compilará el proyecto y lanzará la aplicación CLI.

------------------------------------------------------------------------

## 🐳 Guía rápida para gestionar el entorno MySQL con Docker

### 📁 Requisitos

-   El archivo `docker-compose.yml` debe estar en la raíz del proyecto.
-   Tener instalado **Docker Desktop**.
-   Tener Docker en ejecución.

------------------------------------------------------------------------

### ▶️ Crear e iniciar el servicio por primera vez

``` bash
docker compose up --build
```

Este comando: - Construye la imagen - Arranca el contenedor - Crea
automáticamente la base de datos y las tablas

------------------------------------------------------------------------

### ⏹️ Detener el servicio

``` bash
docker compose down
```

Detiene el contenedor y libera los servicios.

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

Esta guía cubre únicamente la **puesta en marcha del proyecto y la
gestión del entorno Docker**.\
El uso funcional de la aplicación se describe en las páginas de
**Sistema de Menús** y **Dominios**.
