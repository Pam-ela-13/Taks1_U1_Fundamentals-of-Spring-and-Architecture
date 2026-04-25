# 📚 SISTEMA DE BIBLIOTECA - Implementación Completa

## Diagrama de Arquitectura (IoC + Interceptadores + Exception Handling)

```
┌─────────────────────────────────────────────────────────────────┐
│                    HTTP REQUEST: GET /api/libros/1               │
│                  (Header: X-API-KEY: secure-api...)             │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                    ┌──────────▼────────────┐
                    │ ApiKeyInterceptor     │
                    │ preHandle()           │
                    │ ✓ Valida API Key      │ (AUTHENTICATION)
                    │ ✓ Retorna 401 si falla│
                    └──────────┬────────────┘
                               │
                    ┌──────────▼────────────┐
                    │ LoggingInterceptor    │
                    │ preHandle()           │
                    │ ✓ Registra REQUEST    │ (LOGGING)
                    │ ✓ Inicia timer        │
                    └──────────┬────────────┘
                               │
       ┌───────────────────────▼───────────────────────┐
       │   BookController.obtenerPorId(1)              │
       │   ┌───────────────────────────────────────┐   │
       │   │ 1. BookService.obtenerPorId(1)        │   │ (IoC)
       │   │    ↓                                   │   │
       │   │ 2. if (libro == null)                 │   │
       │   │    throw BookNotFoundException(...)   │   │
       │   │    ↓                                   │   │
       │   │ 3. GlobalExceptionHandler             │   │ (Exception Handling)
       │   │    @ExceptionHandler(BookNotFound...) │   │
       │   │    → ResponseEntity with 404          │   │
       │   │                                       │   │
       │   │ 4. Return Map.of(status, mensaje...)  │   │
       │   └───────────────────────────────────────┘   │
       └───────────────┬───────────────────────────────┘
                       │
                    ┌──────────▼────────────┐
                    │ LoggingInterceptor    │
                    │ postHandle()          │
                    │ ✓ Registra RESPONSE   │ (LOGGING)
                    └──────────┬────────────┘
                               │
                    ┌──────────▼────────────┐
                    │ LoggingInterceptor    │
                    │ afterCompletion()     │
                    │ ✓ Calcula tiempo total│ (PERFORMANCE)
                    │ ✓ Alerta si > 1000ms  │
                    └──────────┬────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                    HTTP RESPONSE: 200 OK                        │
│            {"status":"200","mensaje":"OK","libro":{...}}        │
└──────────────────────────────────────────────────────────────────┘
```

---

## 1️⃣ DEPENDENCY INJECTION (IoC)

### Implementación en el Código

```java
// BookController.java - Constructor Injection
@RestController
@RequestMapping("/api/libros")
public class BookController {
    
    private final BookService bookService;
    
    // Spring inyecta BookService automáticamente
    public BookController(BookService bookService) {
        this.bookService = bookService;  // ← Inyección
    }
}

// BookService.java - Servicio inyectado
@Service
public class BookService {
    
    private final Map<Long, BookModel> libros = new HashMap<>();
    
    public BookModel obtenerPorId(Long id) {
        return libros.get(id);  // ← Sin dependencias externas
    }
}
```

### Ventajas
✅ **Desacoplamiento** - BookController no crea BookService
✅ **Testeable** - Fácil mockear BookService en tests
✅ **Flexible** - Puedes cambiar la implementación fácilmente

---

## 2️⃣ EXCEPTION HANDLING

### Excepciones Personalizadas

```java
// book/BookNotFoundException.java
public class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(String mensaje) {
        super(mensaje);
    }
}

// book/InvalidIsbnException.java
public class InvalidIsbnException extends RuntimeException {
    public InvalidIsbnException(String mensaje) {
        super(mensaje);
    }
}

// book/BookNotAvailableException.java
public class BookNotAvailableException extends RuntimeException {
    public BookNotAvailableException(String mensaje) {
        super(mensaje);
    }
}
```

### Manejo Global (GlobalExceptionHandler)

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    // Captura BookNotFoundException globalmente
    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ErrorResponse> libroNoEncontrado(
            BookNotFoundException ex) {
        
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)  // 404
                .body(ErrorResponse.of(404, ex.getMessage()));
    }
    
    // Captura InvalidIsbnException globalmente
    @ExceptionHandler(InvalidIsbnException.class)
    public ResponseEntity<ErrorResponse> isbnInvalido(
            InvalidIsbnException ex) {
        
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)  // 400
                .body(ErrorResponse.of(400, ex.getMessage()));
    }
    
    // Captura BookNotAvailableException globalmente
    @ExceptionHandler(BookNotAvailableException.class)
    public ResponseEntity<ErrorResponse> libroNoDisponible(
            BookNotAvailableException ex) {
        
        return ResponseEntity
                .status(HttpStatus.CONFLICT)  // 409
                .body(ErrorResponse.of(409, ex.getMessage()));
    }
}
```

### Flujo de Manejo de Excepciones

```
1. BookService.obtenerPorId(999)
   ↓
2. if (libro == null)
   throw new BookNotFoundException("Libro no encontrado")
   ↓
3. GlobalExceptionHandler.libroNoEncontrado() ← @ExceptionHandler
   ↓
4. return ResponseEntity.status(404).body(ErrorResponse...)
   ↓
5. Cliente recibe JSON con error 404
```

---

## 3️⃣ HTTP INTERCEPTORS

### Configuración en Spring (WebConfig.java)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        
        // Interceptor 1: AUTHENTICATION
        registry.addInterceptor(apiKeyInterceptor)
                .addPathPatterns("/api/**")        // Aplica a /api/**
                .excludePathPatterns("/hello/**"); // Excluye /hello/**
        
        // Interceptor 2: LOGGING + PERFORMANCE
        registry.addInterceptor(loggingInterceptor)
                .addPathPatterns("/**");           // Aplica a todas
    }
}
```

### Interceptor 1: ApiKeyInterceptor (AUTHENTICATION)

```java
@Component
public class ApiKeyInterceptor implements HandlerInterceptor {
    
    @Value("${app.api-key}")
    private String apiKeyValida;
    
    // Ejecuta ANTES del controller
    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        
        String apiKey = request.getHeader("X-API-KEY");
        
        // ✓ API Key válida → continúa
        if (apiKeyValida.equals(apiKey)) {
            return true;  // Continúa al siguiente interceptador
        }
        
        // ❌ API Key inválida → lanza excepción
        throw new ApiKeyInvalidaException("Header X-API-KEY es obligatorio");
    }
}
```

### Interceptor 2: LoggingInterceptor (LOGGING + PERFORMANCE)

```java
@Component
public class LoggingInterceptor implements HandlerInterceptor {
    
    // FASE 1: ANTES del controller (LOGGING entrada)
    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        
        log.info("📝 Método: {}", request.getMethod());
        log.info("📝 URI: {}", request.getRequestURI());
        log.info("📝 IP Cliente: {}", request.getRemoteAddr());
        
        // Inicia timer para medir performance
        long inicioMs = System.currentTimeMillis();
        request.setAttribute("tiempoInicio", inicioMs);
        
        return true;  // Continúa
    }
    
    // FASE 2: DESPUÉS del controller (LOGGING salida)
    @Override
    public void postHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           ModelAndView modelAndView) {
        
        log.info("✓ Status Code: {}", response.getStatus());
        log.info("✓ Content-Type: {}", response.getContentType());
    }
    
    // FASE 3: AL FINAL (PERFORMANCE + cleanup)
    @Override
    public void afterCompletion(HttpServletRequest request,
                               HttpServletResponse response,
                               Object handler,
                               Exception ex) {
        
        // Calcula tiempo total
        Long inicioMs = (Long) request.getAttribute("tiempoInicio");
        long tiempoTotal = System.currentTimeMillis() - inicioMs;
        
        log.info("⏱️  Tiempo total: {} ms", tiempoTotal);
        
        // Alerta si es lento
        if (tiempoTotal > 1000) {
            log.warn("⚠️ REQUEST LENTO: {} ms", tiempoTotal);
        }
        
        // Log de excepciones si ocurrieron
        if (ex != null) {
            log.error("❌ EXCEPCIÓN: {}", ex.getMessage());
        }
    }
}
```

### Orden de Ejecución

Para una solicitud a `GET /api/libros/1`:

```
1. ApiKeyInterceptor.preHandle()      ← Valida X-API-KEY
2. LoggingInterceptor.preHandle()     ← Registra entrada + inicia timer
3. [BookController.obtenerPorId() ejecuta]
4. LoggingInterceptor.postHandle()    ← Registra respuesta
5. LoggingInterceptor.afterCompletion()← Calcula tiempo
6. Response enviada al cliente
```

---

## 📋 Endpoints Disponibles

### GET - Obtener todos los libros
```
GET /api/libros
Header: X-API-KEY: secure-api-key-12345

Response (200 OK):
{
  "status": "200",
  "mensaje": "OK",
  "total": 3,
  "libros": [
    {
      "id": 1,
      "titulo": "El Quijote",
      "autor": "Cervantes",
      "disponible": true
    }
  ]
}
```

### GET - Obtener un libro específico
```
GET /api/libros/1
Header: X-API-KEY: secure-api-key-12345

Response (200 OK):
{
  "status": "200",
  "mensaje": "OK",
  "libro": {
    "id": 1,
    "titulo": "El Quijote",
    "autor": "Cervantes",
    "isbn": "ISBN-001",
    "paginas": 1072,
    "genero": "Novela",
    "disponible": true
  }
}
```

### GET - Libro no encontrado (Exception Handling)
```
GET /api/libros/999
Header: X-API-KEY: secure-api-key-12345

Response (404 NOT FOUND):
{
  "codigo": 404,
  "mensaje": "Libro con ID 999 no encontrado",
  "timestamp": "2026-04-25T02:15:30"
}
```

### POST - Crear nuevo libro
```
POST /api/libros
Header: X-API-KEY: secure-api-key-12345
Content-Type: application/json

Body:
{
  "titulo": "Clean Code",
  "autor": "Robert C. Martin",
  "isbn": "ISBN-123",
  "paginas": 464,
  "genero": "Programación"
}

Response (201 CREATED):
{
  "status": "201",
  "mensaje": "Libro creado exitosamente",
  "libro": {
    "id": 4,
    "titulo": "Clean Code",
    "autor": "Robert C. Martin",
    "isbn": "ISBN-123",
    "paginas": 464,
    "genero": "Programación",
    "disponible": true
  }
}
```

### POST - Prestar un libro
```
POST /api/libros/1/prestar
Header: X-API-KEY: secure-api-key-12345

Response (200 OK):
{
  "status": "200",
  "mensaje": "Libro prestado exitosamente",
  "libro": {
    "id": 1,
    "titulo": "El Quijote",
    "disponible": false
  }
}
```

### POST - Devolver un libro
```
POST /api/libros/1/devolver
Header: X-API-KEY: secure-api-key-12345

Response (200 OK):
{
  "status": "200",
  "mensaje": "Libro devuelto exitosamente",
  "libro": {
    "id": 1,
    "titulo": "El Quijote",
    "disponible": true
  }
}
```

### SIN Header X-API-KEY (Authentication falla)
```
GET /api/libros
[Sin header X-API-KEY]

Response (401 UNAUTHORIZED):
{
  "codigo": 401,
  "mensaje": "Header X-API-KEY es obligatorio",
  "timestamp": "2026-04-25T02:15:30"
}
```

---

## 🎯 Resumen de los 3 Conceptos

| Concepto | Componente | Propósito |
|----------|-----------|----------|
| **Dependency Injection (IoC)** | BookController → BookService | Desacoplamiento de componentes |
| **Exception Handling** | GlobalExceptionHandler + @ExceptionHandler | Manejo centralizado de errores |
| **HTTP Interceptors** | ApiKeyInterceptor + LoggingInterceptor | Autenticación, Logging, Performance |

---

## 📝 Pasos para Ejecutar

1. **Compilar:**
   ```bash
   mvn clean compile
   ```

2. **Ejecutar:**
   ```bash
   mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
   ```

3. **Probar en Postman:**
   - Importar colección o crear requests manualmente
   - Agregar header: `X-API-KEY: secure-api-key-12345`
   - Ejecutar endpoints

4. **Ver logs:**
   - Los interceptadores registran todo en la consola
   - Verás LOGGING, PERFORMANCE, y detalles de AUTHENTICATION

---

**✅ Sistema de Biblioteca completamente funcional demostrando:**
- ✓ Dependency Injection (IoC)
- ✓ Exception Handling Global
- ✓ HTTP Interceptors (Authentication, Logging, Performance)
