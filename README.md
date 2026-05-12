# Refactorización con SOLID, DAO/DTO y @ControllerAdvice

Aplicación Spring Boot de catálogo de productos refactorizada aplicando principios SOLID (SRP y DIP), patrones DAO y DTO con Factory para conversión de objetos, y manejo centralizado de excepciones mediante `@RestControllerAdvice`.

---

## Prerrequisitos

- Java 17 o superior
- Maven 3.9.x
- Spring Boot 3.2.x
- IDE con soporte Java (IntelliJ IDEA o VS Code con Extension Pack for Java)
- Dependencias: Spring Web, Spring Data JPA, H2 Database, Validation

---

## Cómo ejecutar el proyecto

### 1. Compilar

```bash
mvn compile
```

### 2. Iniciar la aplicación

```bash
mvn spring-boot:run
```

La aplicación inicia en `http://localhost:8080`.  
No requiere base de datos externa — usa **H2 en memoria** automáticamente.  
Consola H2 disponible en: `http://localhost:8080/h2-console`

---

## Estructura del Proyecto

```
src/main/java/com/empresa/catalogo/
├── controller/
│   └── ProductoController.java
├── service/
│   ├── ProductoService.java          (interfaz)
│   └── ProductoServiceImpl.java      (implementación)
├── repository/
│   └── ProductoRepository.java
├── dto/
│   ├── ProductoRequestDTO.java
│   └── ProductoResponseDTO.java
├── entity/
│   └── Producto.java
├── factory/
│   └── ProductoFactory.java
└── exception/
    ├── ApiError.java
    ├── GlobalExceptionHandler.java
    └── RecursoNoEncontradoException.java
```

---

## Arquitectura en Capas

```
[ProductoController]
        |
        | depende de la interfaz (DIP)
        v
[ProductoService]  <-- interfaz
        |
        | implementa
        v
[ProductoServiceImpl]
        |               |
        v               v
[ProductoRepository]  [ProductoFactory]
        |               |             |
        v               v             v
   [Producto]    [RequestDTO]   [ResponseDTO]

[GlobalExceptionHandler] --> [ApiError]
        |
        |-- RecursoNoEncontradoException  --> 404
        |-- MethodArgumentNotValidException --> 400
        |-- Exception (genérica)          --> 500
```

**Relaciones entre componentes:**

- `ProductoController` usa `ProductoService` (interfaz)
- `ProductoServiceImpl` usa `ProductoRepository` y `ProductoFactory`
- `ProductoFactory` convierte entre `Producto` ↔ `ProductoRequestDTO` / `ProductoResponseDTO`
- `GlobalExceptionHandler` intercepta excepciones de toda la aplicación

---

## Principios SOLID Aplicados

### SRP — Single Responsibility Principle

Cada clase tiene una única responsabilidad:

- `ProductoController` → maneja peticiones HTTP
- `ProductoServiceImpl` → contiene la lógica de negocio
- `ProductoRepository` → gestiona el acceso a datos
- `ProductoFactory` → realiza conversiones entre objetos
- `GlobalExceptionHandler` → maneja y estandariza errores

### DIP — Dependency Inversion Principle

`ProductoController` depende de la interfaz `ProductoService`, no de la implementación concreta `ProductoServiceImpl`. Spring inyecta la implementación en tiempo de ejecución mediante inversión de control (IoC).

---

## Patrones Implementados

| Patrón | Clase | Descripción |
|--------|-------|-------------|
| DAO | `ProductoRepository` | Extiende `JpaRepository`, encapsula acceso a datos |
| DTO | `ProductoRequestDTO` / `ProductoResponseDTO` | Separan entrada y salida de la API |
| Factory | `ProductoFactory` | Centraliza conversión entre entidad y DTOs |

---

## Endpoints Disponibles

| Método | URL | Descripción | Status |
|--------|-----|-------------|--------|
| GET | `/api/productos` | Lista todos los productos activos | 200 |
| GET | `/api/productos/{id}` | Busca un producto por id | 200 / 404 |
| POST | `/api/productos` | Crea un nuevo producto | 201 / 400 |
| DELETE | `/api/productos/{id}` | Elimina un producto por id | 204 / 404 |

### Ejemplo de request POST

```json
{
  "nombre": "Laptop",
  "precio": 3500000,
  "categoria": "ELECTRONICA"
}
```

### Ejemplo de response exitoso (201)

```json
{
  "id": 1,
  "nombre": "Laptop",
  "precio": 3500000.0,
  "categoria": "ELECTRONICA"
}
```

---

## Manejo de Errores — GlobalExceptionHandler

Todos los errores retornan un JSON estandarizado con la estructura `ApiError`:

```json
{
  "status": 404,
  "error": "Not Found",
  "mensaje": "Producto con id 999 no encontrado.",
  "timestamp": "2026-05-12 00:40:22",
  "path": "/api/productos/999"
}
```

| Excepción | Status | Descripción |
|-----------|--------|-------------|
| `RecursoNoEncontradoException` | 404 | Producto no existe en la base de datos |
| `MethodArgumentNotValidException` | 400 | Campos inválidos en el request body |
| `Exception` | 500 | Error inesperado del servidor |

---

## Descripción de Clases Principales

### `ProductoRequestDTO`
DTO de entrada con validaciones Bean Validation:
- `@NotBlank` en `nombre` — el nombre no puede estar vacío
- `@Positive` en `precio` — el precio debe ser mayor a cero

### `ProductoResponseDTO`
DTO de salida que expone solo los campos necesarios: `id`, `nombre`, `precio` y `categoria`. No expone el campo `activo` ni metadatos internos.

### `ProductoFactory`
Componente Spring (`@Component`) que centraliza la conversión:
- `toEntity(ProductoRequestDTO)` → convierte el DTO de entrada en entidad JPA
- `toResponseDTO(Producto)` → convierte la entidad en DTO de salida

### `ProductoRepository`
Interfaz DAO que extiende `JpaRepository<Producto, Long>`. Agrega el método `findByActivoTrue()` para listar solo productos activos.

### `GlobalExceptionHandler`
Anotado con `@RestControllerAdvice`, intercepta excepciones de toda la aplicación y retorna respuestas JSON estandarizadas con `ApiError`.

---

## Evidencias

### Checkpoint 1 — Compilación exitosa
![mvn compile](capturas/mvn-compile.png)

### Checkpoint 2 — POST exitoso retornando DTO de 

![GET exitoso](capturas/listar-producto.png)
![POST exitoso](capturas/crear-producto.png)

### Checkpoint 3 — Manejo de errores 404 y 400
![Error 404](capturas/error-404.png)
![Error 400](capturas/error-400.png)