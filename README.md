# API REST de áreas críticas y evaluaciones ferroviarias

API REST para registrar **áreas críticas de deforestación** y las **evaluaciones de viabilidad** de las rutas ferroviarias que pasan por ellas. Cada área guarda su ubicación (latitud y longitud) y un índice de deforestación; cada evaluación guarda la ruta analizada, el informe de viabilidad y la fecha, y pertenece a un área.

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.11-6DB33F?logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-CORS-6DB33F?logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-sigdb-4479A1?logo=mysql&logoColor=white)
![MapStruct](https://img.shields.io/badge/MapStruct-1.6.2-E34F26)
![Maven](https://img.shields.io/badge/Maven-wrapper-C71A36?logo=apachemaven&logoColor=white)

## Videos

| Video | Enlace |
|---|---|
| Explicación de la API (en español) | [Ver en YouTube](https://youtu.be/sjQ2VTiSGKc) |
| Explanation of the API (in English) | [Watch on YouTube](https://youtu.be/7CWe_uatDps) |

## Contenido

1. [Arquitectura](#arquitectura)
2. [Modelo de datos](#modelo-de-datos)
3. [API](#api)
4. [Validaciones y errores](#validaciones-y-errores)
5. [Cómo ejecutarlo](#cómo-ejecutarlo)
6. [Estructura del proyecto](#estructura-del-proyecto)
7. [Limitaciones conocidas](#limitaciones-conocidas)

## Arquitectura

La API está organizada en tres capas: controladores, servicios y repositorios de Spring Data JPA. Los controladores reciben y devuelven DTO, así que las entidades no salen directamente por la API. Las dos entidades convierten sus datos de forma distinta: `AreaCriticaServicio` lo hace a mano y `EvaluacionFerroviariaServicio` usa un mapper generado con **MapStruct**.

Antes de crear una evaluación, su servicio consulta `AreaCriticaRepositorio` para comprobar que el área exista. Los errores de toda la API pasan por `ManejadorGlobalExcepcion` (`@ControllerAdvice`), que los convierte en respuestas HTTP. Spring Security está configurado para CORS desde `http://localhost:3000`, el origen del frontend, pero deja todas las rutas abiertas.

![Diagrama de componentes](docs/diagramas/01-componentes.svg)

## Modelo de datos

Hibernate crea las dos tablas en la base `sigdb` al arrancar. Un área crítica tiene cero o más evaluaciones, y cada evaluación pertenece a una sola área por la clave foránea `area_critica_id`. La relación tiene `cascade = ALL`: al borrar un área se borran también sus evaluaciones.

![Modelo de datos](docs/diagramas/02-modelo-datos.svg)

## API

Base: `http://localhost:8080`. Todas las rutas son públicas.

### Áreas críticas: `/api/areas-criticas`

| Método | Ruta | Qué hace | Respuesta |
|---|---|---|---|
| `GET` | `/api/areas-criticas` | Lista todas las áreas | `200` |
| `GET` | `/api/areas-criticas/{id}` | Devuelve un área | `200` o `404` |
| `POST` | `/api/areas-criticas` | Crea un área | `200` con el área creada |
| `PUT` | `/api/areas-criticas/{id}` | Actualiza un área | `200` o `404` |
| `DELETE` | `/api/areas-criticas/{id}` | Borra un área y sus evaluaciones | `204` o `404` |

```json
{
  "nombre": "Corredor Magdalena Medio",
  "descripcion": "Zona con pérdida de bosque en los últimos cinco años",
  "latitud": 6.25,
  "longitud": -74.58,
  "indiceDeforestacion": 0.37
}
```

### Evaluaciones ferroviarias: `/api/evaluaciones-ferroviarias`

| Método | Ruta | Qué hace | Respuesta |
|---|---|---|---|
| `GET` | `/api/evaluaciones-ferroviarias` | Lista todas las evaluaciones | `200` |
| `GET` | `/api/evaluaciones-ferroviarias/{id}` | Devuelve una evaluación | `200` o `404` |
| `POST` | `/api/evaluaciones-ferroviarias` | Crea una evaluación para un área existente | `200`, o `404` si el área no existe |
| `PUT` | `/api/evaluaciones-ferroviarias/{id}` | Actualiza ruta, informe y fecha | `200` o `404` |
| `DELETE` | `/api/evaluaciones-ferroviarias/{id}` | Borra una evaluación | `204` o `404` |

```json
{
  "nombreRuta": "Tramo La Dorada - Chiriguaná",
  "informeViabilidad": "Viable con medidas de compensación ambiental",
  "fechaEvaluacion": "2024-11-30T10:00:00",
  "areaCriticaEntityId": 1
}
```

### Ejemplo con curl

```bash
curl -X POST http://localhost:8080/api/areas-criticas \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Corredor Magdalena Medio","descripcion":"Zona con pérdida de bosque","latitud":6.25,"longitud":-74.58,"indiceDeforestacion":0.37}'

curl http://localhost:8080/api/areas-criticas
```

## Validaciones y errores

Las reglas están anotadas en las entidades y las aplica Hibernate al guardar.

| Campo | Regla |
|---|---|
| `nombre` (área) | Obligatorio, de 2 a 100 caracteres |
| `descripcion` (área) | Obligatoria, de 10 a 500 caracteres |
| `latitud`, `longitud` | Obligatorias |
| `indiceDeforestacion` | Opcional |
| `nombreRuta` | Obligatorio, de 2 a 200 caracteres |
| `informeViabilidad` | Obligatorio, de 10 a 500 caracteres |
| `fechaEvaluacion` | Obligatoria, no puede ser futura |
| `areaCriticaEntityId` | Debe ser un área existente |

| Situación | Respuesta |
|---|---|
| El id buscado no existe (`RecursoNoEncontradoExcepcion`) | `404` con el mensaje, por ejemplo "Area critica no encontrada" |
| Cualquier otro error, incluidos datos que no cumplen las reglas | `500` "Error interno del servidor" |

## Cómo ejecutarlo

Requisitos: Java 17 y MySQL. Maven no hace falta, porque el proyecto trae el wrapper.

1. Crea la base de datos:

   ```sql
   CREATE DATABASE sigdb;
   ```

   La conexión usa el usuario `root` sin contraseña. Si tu MySQL es distinto, cambia `spring.datasource.username` y `spring.datasource.password` en `src/main/resources/application.properties`.

2. Arranca la API:

   ```bash
   cd Proyecto/cruddeforestacionapi
   ./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
   ```

   Queda en `http://localhost:8080` y las tablas se crean solas.

## Estructura del proyecto

```
Proyecto/cruddeforestacionapi/src/main/java/com/empresa/cruddeforestacionapi/
├── CrudDeforestacionApiApplication.java
├── config/        SeguridadConfig (CORS y reglas de acceso)
├── controller/    AreaCriticaControlador, EvaluacionFerroviariaControlador
├── service/       AreaCriticaServicio, EvaluacionFerroviariaServicio
├── repository/    AreaCriticaRepositorio, EvaluacionFerroviariaRepositorio
├── entity/        AreaCriticaEntity, EvaluacionFerroviariaEntity
├── dto/           AreaCriticaDTO, EvaluacionFerroviariaDTO
├── util/          EvaluacionFerroviariaMapper (MapStruct)
└── excepcion/     ManejadorGlobalExcepcion, RecursoNoEncontradoExcepcion
```

`VistaAreasCriticasControlador`, `VistaAreasCriticasServicio`, `VistaAreaCriticaDTO` y `DatabaseInitializer` están vacías: son espacios reservados para una vista combinada de áreas con sus evaluaciones y para cargar datos iniciales.

## Limitaciones conocidas

- **Sin autenticación.** Spring Security está incluido, pero `anyRequest().permitAll()` deja todo abierto. El JWT está previsto en un comentario y no se implementó.
- **Los datos inválidos responden 500 y no 400.** Los controladores no usan `@Valid`, así que las reglas solo se revisan al guardar en la base, y ese error termina en el manejador genérico.
- **No se puede cambiar el área de una evaluación.** El `PUT` de evaluaciones actualiza ruta, informe y fecha, pero ignora `areaCriticaEntityId`.
- **Crear responde 200 y no 201.** Los `POST` devuelven el recurso creado con `200 OK`.
- **Sin pruebas propias.** Solo está la prueba de arranque que genera Spring Initializr, y necesita MySQL corriendo.
