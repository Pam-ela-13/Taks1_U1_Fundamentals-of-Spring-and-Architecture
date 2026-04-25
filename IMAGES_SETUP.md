# Configuración de Imágenes para el Reporte

## Instrucciones para copiar las imágenes

El reporte LaTeX espera las siguientes imágenes en la carpeta `images/`. Por favor, copia y renombra tus screenshots según lo siguiente:

### Imágenes de Código Fuente:
1. **1-BookService-ServiceAnnotation.png**
   - Captura: BookModel.java mostrando los getters/setters
   - Ubicación: `images/1-BookService-ServiceAnnotation.png`

2. **2-GlobalExceptionHandler-ControllerAdvice.png**
   - Captura: GlobalExceptionHandler.java completo con @ControllerAdvice
   - Ubicación: `images/2-GlobalExceptionHandler-ControllerAdvice.png`

3. **3-LoggingInterceptor-preHandle.png**
   - Captura: LoggingInterceptor.java mostrando el método preHandle()
   - Ubicación: `images/3-LoggingInterceptor-preHandle.png`

4. **4-LoggingInterceptor-postHandle-afterCompletion.png**
   - Captura: LoggingInterceptor.java mostrando postHandle() y afterCompletion()
   - Ubicación: `images/4-LoggingInterceptor-postHandle-afterCompletion.png`

### Imágenes de Pruebas en Postman:

5. **5-Postman-GET-200-OK-Success.png**
   - Captura: GET /api/libros con header X-API-KEY válido - Respuesta 200 OK
   - Ubicación: `images/5-Postman-GET-200-OK-Success.png`

6. **6-Postman-404-NotFound.png**
   - Captura: GET /api/libros/999 - Respuesta 404 Not Found
   - Ubicación: `images/6-Postman-404-NotFound.png`

7. **7-Postman-500-InternalServerError.png**
   - Captura: POST /api/reportes/generar error 500
   - Ubicación: `images/7-Postman-500-InternalServerError.png`

## Estructura de Carpetas

```
Task1/
├── images/
│   ├── 1-BookService-ServiceAnnotation.png
│   ├── 2-GlobalExceptionHandler-ControllerAdvice.png
│   ├── 3-LoggingInterceptor-preHandle.png
│   ├── 4-LoggingInterceptor-postHandle-afterCompletion.png
│   ├── 5-Postman-GET-200-OK-Success.png
│   ├── 6-Postman-404-NotFound.png
│   └── 7-Postman-500-InternalServerError.png
├── Academic_Report.tex
└── ...otros archivos...
```

## Pasos:

1. Copia cada screenshot que hayas capturado
2. Pégalos en la carpeta `images/` del proyecto
3. Renombra cada uno según los nombres especificados arriba
4. Genera el PDF del documento LaTeX (compilar con `pdflatex` o tu editor favorito)

## Notas:

- Las imágenes deben estar en formato PNG o JPG
- La resolución recomendada es 1920x1080 o mayor
- Asegúrate de que los nombres de archivo sean exactos (distinguen mayúsculas/minúsculas en Linux/Mac)
