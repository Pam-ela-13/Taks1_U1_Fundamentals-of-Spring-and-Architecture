# 📚 SISTEMA DE BIBLIOTECA - SIMPLE

## Estructura

```
src/main/java/com/example/Task1/
├── book/
│   ├── BookModel.java          (6 atributos simples)
│   ├── BookService.java        (3 métodos)
│   └── BookNotFoundException.java
├── controller/
│   └── BookController.java     (3 endpoints)
├── exception/
│   ├── GlobalExceptionHandler.java  (404 / 500)
│   └── ErrorResponse.java
├── config/
│   └── WebConfig.java          (Interceptors)
└── interceptor/
    ├── ApiKeyInterceptor.java  (Validar header)
    └── LoggingInterceptor.java (Log de requests)
```

---

## 3 Endpoints

### 1️⃣ GET /api/libros
```
Obtiene todos los libros

Respuesta 200:
{
  "status": "200",
  "total": 2,
  "libros": [
    {"id": 1, "titulo": "El Quijote", "autor": "Cervantes", ...},
    {"id": 2, "titulo": "1984", "autor": "Orwell", ...}
  ]
}
```

### 2️⃣ GET /api/libros/{id}
```
Obtiene un libro por ID

Respuesta 200:
{
  "status": "200",
  "libro": {"id": 1, "titulo": "El Quijote", ...}
}

Respuesta 404:
{
  "codigo": 404,
  "mensaje": "Libro no encontrado"
}
```

### 3️⃣ POST /api/libros
```
Crea un nuevo libro

Request:
{
  "titulo": "Mi Libro",
  "autor": "Juan",
  "isbn": "ISBN-123",
  "paginas": 200,
  "genero": "Ficción"
}

Respuesta 200:
{
  "status": "200",
  "libro": {"id": 3, "titulo": "Mi Libro", ...}
}
```

---

## 3 Conceptos

### 1. Dependency Injection (IoC)
```java
@RestController
public class BookController {
    private final BookService bookService;  // ← Inyectado
    
    public BookController(BookService bookService) {
        this.bookService = bookService;
    }
}
```

### 2. Exception Handling
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ErrorResponse> handle(BookNotFoundException ex) {
        return ResponseEntity.status(404)
            .body(ErrorResponse.of(404, ex.getMessage()));
    }
}
```

### 3. HTTP Interceptor
```java
@Component
public class LoggingInterceptor implements HandlerInterceptor {
    public boolean preHandle(HttpServletRequest request, ...) {
        log.info("📝 {}", request.getMethod());  // Log antes
        return true;
    }
    
    public void afterCompletion(HttpServletRequest request, ...) {
        log.info("✅ {}", response.getStatus());  // Log después
    }
}
```

---

## Cómo Usar

### 1. Compilar
```bash
mvn clean compile
```

### 2. Ejecutar
```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```

### 3. Probar
```bash
# GET todos los libros
curl -H "X-API-KEY: secure-api-key-12345" \
  http://localhost:8090/api/libros

# GET libro 1
curl -H "X-API-KEY: secure-api-key-12345" \
  http://localhost:8090/api/libros/1

# POST crear libro
curl -X POST \
  -H "X-API-KEY: secure-api-key-12345" \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Nuevo","autor":"Juan","isbn":"ISBN-456","paginas":100,"genero":"Novela"}' \
  http://localhost:8090/api/libros
```

---

## Códigos HTTP

- ✅ **200 OK** - Solicitud exitosa
- ❌ **404 NOT FOUND** - Recurso no existe
- ❌ **500 ERROR** - Error interno

---

## BookService (Completo)

```java
@Service
public class BookService {
    private Map<Long, BookModel> libros = new HashMap<>();
    
    public List<BookModel> obtenerTodos() {
        return new ArrayList<>(libros.values());
    }
    
    public BookModel obtenerPorId(Long id) {
        BookModel libro = libros.get(id);
        if (libro == null) 
            throw new BookNotFoundException("Libro no encontrado");
        return libro;
    }
    
    public BookModel crearLibro(BookModel libro) {
        Long id = (long) (libros.size() + 1);
        libro.setId(id);
        libros.put(id, libro);
        return libro;
    }
}
```

---

**✅ Código simple, pequeño, solo para ejemplo.**
