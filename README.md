# EventPass — Microservicio de Eventos

Microservicio REST de **EventPass** encargado de administrar los **eventos**, junto con la información geográfica necesaria para asociarlos a **comunas y regiones**.

El servicio está desarrollado con **Java 21**, **Spring Boot 4.1.1**, **Spring Data JPA**, **Hibernate** y **Jakarta Bean Validation**.

Forma parte del proyecto académico **EventPass**, desarrollado para la asignatura **Java: Diseño y Construcción de Soluciones Nativas en Nube (JVY0101)**.

---

## 1. Funcionalidades

El microservicio permite:

- Crear, consultar, actualizar y eliminar regiones.
- Crear, consultar, actualizar y eliminar comunas.
- Asociar comunas a regiones existentes.
- Crear, consultar, actualizar y eliminar eventos.
- Asociar eventos a comunas existentes.
- Validar los valores numéricos utilizados por los eventos.
- Validar que el aforo disponible no supere el aforo máximo.
- Persistir información mediante una base de datos MySQL en el entorno Docker.
- Exponer endpoints REST para integración con los demás componentes de EventPass.
- Ejecutarse de manera independiente o como parte del entorno Docker Compose general del proyecto.

---

## 2. Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Java 21 | Lenguaje principal |
| Spring Boot 4.1.1 | Framework principal |
| Spring Web MVC | Implementación de endpoints REST |
| Spring Data JPA | Acceso a datos |
| Hibernate | ORM y persistencia |
| Jakarta Bean Validation | Validación de datos |
| MySQL | Base de datos del entorno Docker |
| Maven / Maven Wrapper | Compilación, pruebas y empaquetado |
| Docker | Contenerización del microservicio |
| Docker Compose | Ejecución del sistema distribuido local |
| JUnit / Spring Boot Test | Pruebas automatizadas |

---

## 3. Arquitectura

El proyecto utiliza una arquitectura organizada por capas.

```text
src/
├── main/
│   ├── java/
│   │   └── com/alonsoravanalrubenvelazquez/
│   │       └── ep_ms_java_eventos/
│   │
│   │           ├── controllers/
│   │           │   ├── RegionRestController.java
│   │           │   ├── ComunaRestController.java
│   │           │   └── EventoRestController.java
│   │           │
│   │           ├── services/
│   │           │   ├── RegionService.java
│   │           │   ├── RegionServiceImpl.java
│   │           │   ├── ComunaService.java
│   │           │   ├── ComunaServiceImpl.java
│   │           │   ├── EventoService.java
│   │           │   └── EventoServiceImpl.java
│   │           │
│   │           ├── repositories/
│   │           │   ├── RegionRepository.java
│   │           │   ├── ComunaRepository.java
│   │           │   └── EventoRepository.java
│   │           │
│   │           ├── models/
│   │           │   ├── Region.java
│   │           │   ├── Comuna.java
│   │           │   └── Evento.java
│   │           │
│   │           └── EpMsJavaEventosApplication.java
│   │
│   └── resources/
│       └── application.properties
│
└── test/
```

### Responsabilidad de las capas

- **Controller:** recibe solicitudes HTTP y devuelve respuestas REST.
- **Service:** implementa reglas de negocio y validaciones.
- **Repository:** proporciona acceso a la base de datos mediante Spring Data JPA.
- **Model:** representa las entidades persistidas mediante JPA.

---

## 4. Modelo de datos

El microservicio utiliza tres entidades principales:

```text
Region
  |
  | 1:N
  v
Comuna
  |
  | 1:N
  v
Evento
```

### Región

Una región puede contener múltiples comunas.

Campos principales:

```text
id
nombre
```

---

### Comuna

Cada comuna pertenece a una región.

Campos principales:

```text
id
nombre
region
```

Relación:

```text
Region 1 ───── N Comuna
```

---

### Evento

Cada evento pertenece a una comuna.

Campos principales:

```text
id
nombre
descripcion
fecha
recinto
precio
aforoMaximo
aforoDisponible
comuna
```

Relación:

```text
Comuna 1 ───── N Evento
```

---

## 5. Reglas de negocio de Evento

El microservicio aplica validaciones sobre los datos de los eventos.

| Campo | Regla |
|---|---|
| `precio` | Obligatorio y mayor o igual a `0` |
| `aforoMaximo` | Obligatorio y mayor que `0` |
| `aforoDisponible` | Obligatorio y mayor o igual a `0` |
| `aforoDisponible` | No puede superar `aforoMaximo` |
| `comuna.id` | Debe corresponder a una comuna existente |

Estas validaciones permiten evitar eventos con datos inconsistentes.

---

## 6. Requisitos

Para trabajar con el proyecto se recomienda disponer de:

- JDK 21.
- Git.
- Docker Desktop.
- Docker Compose.
- Maven o Maven Wrapper.
- Postman u otro cliente REST.

Comprobar Java:

```bash
java -version
```

Comprobar Docker:

```bash
docker version
```

---

## 7. Clonar el repositorio

```bash
git clone https://github.com/AlonsoRavanal/ep-ms-java-eventos.git
```

Ingresar al proyecto:

```bash
cd ep-ms-java-eventos
```

---

## 8. Compilación

En Windows:

```cmd
mvnw.cmd clean package
```

En Linux o macOS:

```bash
./mvnw clean package
```

Si la operación finaliza correctamente, Maven generará el archivo JAR en:

```text
target/
```

---

## 9. Ejecución local

El microservicio utiliza el puerto:

```text
8082
```

La URL base es:

```text
http://localhost:8082
```

En Windows:

```cmd
mvnw.cmd spring-boot:run
```

En Linux/macOS:

```bash
./mvnw spring-boot:run
```

La configuración de base de datos utilizada al ejecutar directamente el proyecto depende de las propiedades vigentes en `application.properties` y de las variables de entorno configuradas.

---

## 10. Ejecución mediante Docker Compose

EventPass dispone de un archivo `docker-compose.yml` general para ejecutar los distintos microservicios y sus bases de datos.

Los componentes asociados a este repositorio son:

```text
eventos
mysql-eventos
```

El microservicio expone:

```text
8082:8082
```

La base de datos MySQL se ejecuta en un contenedor separado.

Desde el repositorio de infraestructura:

```bash
docker compose up -d
```

Comprobar el estado:

```bash
docker compose ps
```

Una ejecución correcta debe mostrar ambos componentes activos:

```text
eventpass-eventos-1          Up
eventpass-mysql-eventos-1    Up (healthy)
```

Para detener el entorno:

```bash
docker compose down
```

---

## 11. Persistencia con MySQL

En el entorno Docker, el microservicio de Eventos utiliza una instancia MySQL independiente:

```text
mysql-eventos
```

Esta separación permite que cada microservicio disponga de su propia persistencia.

La arquitectura local utiliza bases separadas para:

```text
Usuarios → mysql-usuarios
Eventos  → mysql-eventos
Órdenes  → mysql-ordenes
Tickets  → mysql-tickets
```

Los parámetros de conexión son proporcionados al microservicio mediante la configuración del entorno Docker.

Las contraseñas y credenciales reales no deben almacenarse directamente en el repositorio.

---

## 12. Endpoints REST

URL base:

```text
http://localhost:8082
```

### Regiones

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/regiones` | Listar regiones |
| `GET` | `/api/regiones/{id}` | Consultar una región |
| `POST` | `/api/regiones` | Crear una región |
| `PUT` | `/api/regiones/{id}` | Actualizar una región |
| `DELETE` | `/api/regiones/{id}` | Eliminar una región |

---

### Comunas

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/comunas` | Listar comunas |
| `GET` | `/api/comunas/{id}` | Consultar una comuna |
| `POST` | `/api/comunas` | Crear una comuna |
| `PUT` | `/api/comunas/{id}` | Actualizar una comuna |
| `DELETE` | `/api/comunas/{id}` | Eliminar una comuna |

---

### Eventos

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/eventos` | Listar eventos |
| `GET` | `/api/eventos/{id}` | Consultar un evento |
| `POST` | `/api/eventos` | Crear un evento |
| `PUT` | `/api/eventos/{id}` | Actualizar un evento |
| `DELETE` | `/api/eventos/{id}` | Eliminar un evento |

---

## 13. Flujo de creación de datos

Debido a las relaciones existentes entre las entidades, se recomienda crear los registros en este orden:

```text
Región
  ↓
Comuna
  ↓
Evento
```

La comuna necesita una región existente y el evento necesita una comuna existente.

---

## 14. Crear una región

```http
POST http://localhost:8082/api/regiones
```

Body:

```json
{
  "nombre": "Región Metropolitana de Santiago"
}
```

Resultado esperado:

```text
201 Created
```

La respuesta entrega el ID generado para la región.

---

## 15. Crear una comuna

```http
POST http://localhost:8082/api/comunas
```

Body:

```json
{
  "nombre": "Maipú",
  "region": {
    "id": 1
  }
}
```

El valor de `region.id` debe corresponder a una región existente.

Resultado esperado:

```text
201 Created
```

---

## 16. Crear un evento

```http
POST http://localhost:8082/api/eventos
```

Body:

```json
{
  "nombre": "Concierto de prueba EventPass",
  "descripcion": "Evento creado para probar el microservicio",
  "fecha": "2026-12-15T20:00:00",
  "recinto": "Recinto de prueba",
  "precio": 15000,
  "aforoMaximo": 500,
  "aforoDisponible": 500,
  "comuna": {
    "id": 1
  }
}
```

El valor de `comuna.id` debe corresponder a una comuna existente.

La fecha utiliza el formato:

```text
AAAA-MM-DDTHH:mm:ss
```

Resultado esperado:

```text
201 Created
```

---

## 17. Consultas de prueba

### Regiones

```http
GET http://localhost:8082/api/regiones
```

### Comunas

```http
GET http://localhost:8082/api/comunas
```

### Eventos

```http
GET http://localhost:8082/api/eventos
```

### Evento por ID

```http
GET http://localhost:8082/api/eventos/1
```

Para recursos existentes, las consultas devuelven normalmente:

```text
200 OK
```

Un ID inexistente devuelve:

```text
404 Not Found
```

---

## 18. Actualizar un evento

```http
PUT http://localhost:8082/api/eventos/1
```

Body de ejemplo:

```json
{
  "nombre": "Concierto de prueba EventPass",
  "descripcion": "Evento actualizado desde Postman",
  "fecha": "2026-12-15T20:00:00",
  "recinto": "Recinto de prueba",
  "precio": 20000,
  "aforoMaximo": 500,
  "aforoDisponible": 450,
  "comuna": {
    "id": 1
  }
}
```

Resultado esperado:

```text
200 OK
```

Después se puede comprobar el cambio mediante:

```http
GET http://localhost:8082/api/eventos/1
```

---

## 19. Eliminar un evento

```http
DELETE http://localhost:8082/api/eventos/1
```

Resultado esperado:

```text
204 No Content
```

Después de eliminarlo, una consulta al mismo ID debería devolver:

```text
404 Not Found
```

Si una comuna o región tiene recursos asociados, deben considerarse las restricciones de integridad referencial antes de eliminarla.

---

## 20. Pruebas de validación

Para comprobar las reglas de negocio se pueden modificar individualmente los campos de un evento válido.

### Precio negativo

```json
{
  "precio": -10000
}
```

Resultado esperado:

```text
400 Bad Request
```

### Aforo máximo inválido

```json
{
  "aforoMaximo": 0
}
```

Resultado esperado:

```text
400 Bad Request
```

### Aforo disponible negativo

```json
{
  "aforoDisponible": -1
}
```

Resultado esperado:

```text
400 Bad Request
```

### Aforo disponible superior al máximo

Por ejemplo:

```json
{
  "aforoMaximo": 500,
  "aforoDisponible": 700
}
```

Resultado esperado:

```text
400 Bad Request
```

### Comuna inexistente

```json
{
  "comuna": {
    "id": 999999
  }
}
```

Si esa comuna no existe:

```text
404 Not Found
```

---

## 21. Respuestas HTTP principales

| Código | Significado |
|---|---|
| `200 OK` | Consulta o actualización correcta |
| `201 Created` | Creación correcta |
| `204 No Content` | Eliminación correcta |
| `400 Bad Request` | Datos inválidos |
| `404 Not Found` | Recurso o relación inexistente |

---

## 22. Docker

El repositorio incluye un `Dockerfile` que permite generar la imagen del microservicio.

Construcción:

```bash
docker build -t eventpass-eventos:1.0 .
```

El servicio puede utilizarse posteriormente desde el archivo `docker-compose.yml` general de EventPass.

Comprobar los contenedores:

```bash
docker ps
```

El servicio debería aparecer exponiendo:

```text
0.0.0.0:8082->8082/tcp
```

---

## 23. Compilación y pruebas

Ejecutar pruebas:

```cmd
mvnw.cmd test
```

Compilar:

```cmd
mvnw.cmd clean package
```

También se puede realizar todo mediante:

```cmd
mvnw.cmd clean verify
```

Un resultado correcto debe finalizar con:

```text
BUILD SUCCESS
```

El JAR generado se almacena en:

```text
target/
```

---

## 24. Control de versiones

El proyecto utiliza un flujo basado en ramas Git.

```text
main
└── develop
    └── feature/*
```

### Ramas

- `main`: versión estable.
- `develop`: integración de funcionalidades.
- `feature/*`: desarrollo de cambios específicos.

Las nuevas funcionalidades pueden desarrollarse en una rama `feature`, integrarse mediante Pull Request a `develop` y posteriormente fusionarse a `main` después de su validación.

---

## 25. Integración con EventPass

El microservicio forma parte del conjunto de servicios de EventPass:

```text
EventPass
│
├── Autenticación y Usuarios :8081
├── Eventos                  :8082
├── Órdenes                  :8083
└── Tickets                  :8084
```

En el entorno local, Docker Compose permite iniciar conjuntamente los cuatro microservicios y sus respectivas bases de datos.

El repositorio de infraestructura contiene la configuración común necesaria para levantar este entorno.

---

## 26. Repositorios relacionados

La solución está distribuida en distintos repositorios:

- Microservicio de Autenticación y Usuarios.
- Microservicio de Eventos.
- Microservicio de Órdenes.
- Microservicio de Tickets.
- Repositorio de infraestructura, Docker Compose y función serverless.

---

## Proyecto académico

**Proyecto:** EventPass  
**Microservicio:** Eventos  
**Asignatura:** Java: Diseño y Construcción de Soluciones Nativas en Nube — JVY0101
