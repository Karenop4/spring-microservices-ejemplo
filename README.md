# Guía de Ejecución con Docker

## Requisitos Previos

### 1. Docker Desktop
- Descarga e instala Docker Desktop para Windows: https://www.docker.com/products/docker-desktop/
- Asegúrate de que Docker Desktop esté corriendo antes de ejecutar los comandos

### 2. Verificar instalación
```powershell
docker --version
docker-compose --version
```

## Estructura de Microservicios

El proyecto contiene los siguientes servicios:

- **mysql-db** (Puerto 3306): Base de datos MySQL para estudiantes
- **postgres-db** (Puerto 5432): Base de datos PostgreSQL para cursos
- **config-server** (Puerto 8888): Servidor de configuración centralizada
- **eureka-server** (Puerto 8761): Servidor de descubrimiento de servicios
- **student-service** (Puerto 8090): Microservicio de estudiantes
- **course-service** (Puerto 9090): Microservicio de cursos
- **gateway-service** (Puerto 8080): API Gateway

## Comandos para Ejecutar

### Levantar todos los servicios
```powershell
docker-compose up -d
```

### Ver logs de todos los servicios
```powershell
docker-compose logs -f
```

### Ver logs de un servicio específico
```powershell
docker-compose logs -f config-server
docker-compose logs -f eureka-server
docker-compose logs -f student-service
docker-compose logs -f course-service
docker-compose logs -f gateway-service
```

### Ver el estado de los servicios
```powershell
docker-compose ps
```

### Detener todos los servicios
```powershell
docker-compose down
```

### Detener y eliminar volúmenes (limpia las bases de datos)
```powershell
docker-compose down -v
```

### Reconstruir las imágenes (después de cambios en el código)
```powershell
docker-compose build
docker-compose up -d
```

### Reconstruir y levantar en un solo comando
```powershell
docker-compose up -d --build
```

## Orden de Inicio

Los servicios se inician automáticamente en el orden correcto gracias a las dependencias configuradas:

1. **Bases de datos** (mysql-db y postgres-db)
2. **config-server** - Espera a estar saludable
3. **eureka-server** - Espera al config-server
4. **Servicios de negocio** (student-service y course-service) - Esperan a config-server, eureka-server y sus respectivas bases de datos
5. **gateway-service** - Espera a config-server y eureka-server

## URLs de Acceso

Una vez que todos los servicios estén corriendo:

- **Eureka Dashboard**: http://localhost:8761
- **API Gateway**: http://localhost:8080
- **Student Service**: http://localhost:8080/api/student/**
- **Course Service**: http://localhost:8080/api/course/**
- **Config Server**: http://localhost:8888

## Acceso Directo a Servicios (sin Gateway)

- **Student Service**: http://localhost:8090
- **Course Service**: http://localhost:9090

## Solución de Problemas

### Los servicios no inician correctamente
1. Revisa los logs: `docker-compose logs -f`
2. Verifica que Docker Desktop esté corriendo
3. Asegúrate de que los puertos no estén ocupados por otras aplicaciones

### Cambios en el código no se reflejan
```powershell
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

### Resetear completamente el proyecto
```powershell
docker-compose down -v
docker system prune -a --volumes
docker-compose up -d --build
```

### Ver uso de recursos
```powershell
docker stats
```

## Notas Importantes

- La primera vez que ejecutes `docker-compose up` tardará más tiempo porque necesita descargar las imágenes base y compilar los proyectos
- Los servicios tienen health checks configurados para asegurar que inicien en el orden correcto
- Las bases de datos persisten los datos en volúmenes de Docker
- Si cambias las contraseñas de las bases de datos, debes actualizar las variables de entorno en `docker-compose.yml`

## Configuración de Bases de Datos

### MySQL (Student Service)
- Host: mysql-db (dentro de Docker) / localhost:3306 (desde host)
- Database: studentDb
- User: root
- Password: 150919

### PostgreSQL (Course Service)
- Host: postgres-db (dentro de Docker) / localhost:5432 (desde host)
- Database: coursesDb
- User: postgres
- Password: 150919
