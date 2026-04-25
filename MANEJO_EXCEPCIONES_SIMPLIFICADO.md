# 📚 SISTEMA DE BIBLIOTECA - Manejo Simplificado de Excepciones

## Códigos HTTP Utilizados

```
✅ 200 OK          → Solicitud exitosa
❌ 404 NOT FOUND   → Recurso no encontrado / Error en validación
❌ 500 ERROR       → Error interno del servidor
```

---

## GlobalExceptionHandler Simplificado

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    // BookNotFoundException → 404
    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ErrorResponse> libroNoEncontrado(
            BookNotFoundException ex) {
        return ResponseEntity
                .status(404)
                .body(ErrorResponse.of(404, ex.getMessage()));
    }
    
    // Cualquier otra excepción → 500
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> errorGeneral(Exception ex) {
        return ResponseEntity
                .status(500)
                .body(ErrorResponse.of(500, "Error interno del servidor"));
    }
}
```

---

## Ejemplos de Respuestas

### ✅ 200 OK - Operación Exitosa

```json
// GET /api/libros
{
  "status": "200",
  "mensaje": "OK",
  "total": 3,
  "libros": [...]
}

// POST /api/libros
{
  "status": "200",
  "mensaje": "Libro creado exitosamente",
  "libro": {...}
}

// POST /api/libros/1/prestar
{
  "status": "200",
  "mensaje": "Libro prestado exitosamente",
  "libro": {...}
}
```

### ❌ 404 NOT FOUND - Recurso No Encontrado o Validación Fallida

```json
// GET /api/libros/999
{
  "codigo": 404,
  "mensaje": "Libro con ID 999 no encontrado",
  "timestamp": "2026-04-25T02:15:30"
}

// POST /api/libros (sin ISBN)
{
  "codigo": 404,
  "mensaje": "El ISBN es obligatorio",
  "timestamp": "2026-04-25T02:15:30"
}

// POST /api/libros (ISBN duplicado)
{
  "codigo": 404,
  "mensaje": "Ya existe un libro con ISBN: ISBN-123",
  "timestamp": "2026-04-25T02:15:30"
}

// POST /api/libros/1/prestar (no disponible)
{
  "codigo": 404,
  "mensaje": "El libro 'El Quijote' no está disponible",
  "timestamp": "2026-04-25T02:15:30"
}

// SIN Header X-API-KEY
{
  "codigo": 404,
  "mensaje": "Header X-API-KEY es obligatorio",
  "timestamp": "2026-04-25T02:15:30"
}
```

### ❌ 500 INTERNAL SERVER ERROR - Error No Controlado

```json
{
  "codigo": 500,
  "mensaje": "Error interno del servidor",
  "timestamp": "2026-04-25T02:15:30"
}
```

---

## Mapeo de Excepciones → Códigos HTTP

| Excepción | Código HTTP | Ejemplo |
|-----------|------------|---------|
| `BookNotFoundException` | 404 | Libro no existe / ISBN duplicado / No disponible |
| `TareaNoEncontradaException` | 404 | Tarea no existe |
| `ApiKeyInvalidaException` | 404 | Header X-API-KEY ausente o inválido |
| Cualquier otra excepción | 500 | Error no controlado |

---

## Ventajas de esta Simplificación

✅ **Más simple** - Solo 3 códigos en lugar de 5+
✅ **Fácil de entender** - Cliente sabe exactamente qué pasó
✅ **Consistente** - Todos los errores de validación devuelven 404
✅ **Mantenible** - Menos casos que manejar
✅ **Estándar** - Sigue patrones REST simples

---

## Endpoints y Respuestas Esperadas

### GET /api/libros
```
Status: 200
Body: {"status":"200","mensaje":"OK","total":3,"libros":[...]}
```

### GET /api/libros/1
```
Status: 200
Body: {"status":"200","mensaje":"OK","libro":{...}}
```

### GET /api/libros/999
```
Status: 404
Body: {"codigo":404,"mensaje":"Libro con ID 999 no encontrado",...}
```

### POST /api/libros
```
Status: 200
Body: {"status":"200","mensaje":"Libro creado exitosamente","libro":{...}}
```

### POST /api/libros/1/prestar
```
Status: 200 (disponible)
Body: {"status":"200","mensaje":"Libro prestado exitosamente","libro":{...}}

Status: 404 (no disponible)
Body: {"codigo":404,"mensaje":"El libro no está disponible",...}
```

### DELETE /api/libros/1
```
Status: 200
Body: {"status":"200","mensaje":"Libro eliminado exitosamente"}
```

### Solicitud sin Header X-API-KEY
```
Status: 404
Body: {"codigo":404,"mensaje":"Header X-API-KEY es obligatorio",...}
```

---

**✅ Sistema simplificado a solo 3 códigos HTTP:**
- 200 → Todo bien
- 404 → No encontrado / Validación fallida
- 500 → Error interno
