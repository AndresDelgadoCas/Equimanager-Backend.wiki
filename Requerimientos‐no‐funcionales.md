
# Requerimientos no funcionales — EquiManager

Los requerimientos no funcionales establecen las condiciones de calidad, seguridad, rendimiento y mantenimiento que debe cumplir el sistema EquiManager.

## 1. Requerimientos no funcionales

| ID | Categoría | Requerimiento | Cómo se cumple |
|---|---|---|---|
| RNF01 | Seguridad | Las contraseñas se almacenan cifradas con un algoritmo de hash seguro. | bcrypt (Spring Security). |
| RNF02 | Seguridad | El acceso a toda la API (excepto el login) requiere autenticación, y cada operación se autoriza según el rol. | JWT firmado + matriz de permisos centralizada en `SecurityConfig`. |
| RNF03 | Seguridad | Las credenciales y claves no se guardan en el repositorio. | Variables de entorno / archivo `.env` ignorado por Git. |
| RNF04 | Seguridad | La comunicación en producción debe usar HTTPS. | Lo provee la plataforma de despliegue. |
| RNF05 | Seguridad | La sesión expira automáticamente. | Token con vencimiento configurable (por defecto 8 h). |
| RNF06 | Fiabilidad | Los datos de entrada se validan para evitar información inconsistente. | Validaciones en la API (Bean Validation) y restricciones `CHECK`/`UNIQUE`/`FOREIGN KEY` en la base de datos. |
| RNF07 | Fiabilidad | Los errores se informan con un formato uniforme y mensajes claros. | Manejador global de excepciones (`400`, `401`, `403`, `404`, `409`). |
| RNF08 | Rendimiento | Las consultas habituales deben responder en menos de 3 segundos. | Índices en columnas de búsqueda y relaciones. |
| RNF09 | Usabilidad | La interfaz será intuitiva: un usuario nuevo debe poder registrar un caballo en menos de 3 minutos. | A validar con el frontend. |
| RNF10 | Compatibilidad | La aplicación web funcionará en los navegadores modernos (Chrome, Edge, Firefox, Safari) y será responsive. | A validar con el frontend. |
| RNF11 | Idioma | La interfaz y los mensajes estarán en español. | Mensajes de la API en español. |
| RNF12 | Disponibilidad | El sistema estará accesible en línea durante la jornada laboral del centro. | Despliegue en la nube (pendiente). |
| RNF13 | Persistencia | Los datos se guardan en una base de datos relacional con respaldos periódicos. | PostgreSQL; respaldos según el proveedor de hosting. |
| RNF14 | Mantenibilidad | El código sigue una arquitectura por capas, está modularizado y documentado. | `controller` / `service` / `repository` / `model` / `dto`; README y Swagger. |
| RNF15 | Escalabilidad | Debe permitir agregar nuevos módulos y más registros sin rediseñar el sistema. | API REST sin estado (stateless) y modelo relacional normalizado. |
| RNF16 | Portabilidad | El backend se ejecuta en cualquier sistema con Java 17+; el frontend, en cualquier navegador. | Java + Maven Wrapper. |
| RNF17 | Interoperabilidad | La API está documentada y es consumible por cualquier cliente. | REST + JSON + OpenAPI (Swagger UI en `/swagger-ui.html`). |

---

## 2. Clasificación de los requerimientos

### Seguridad
- RNF01: Protección de contraseñas.
- RNF02: Autenticación y autorización.
- RNF03: Protección de credenciales.
- RNF04: Comunicación segura mediante HTTPS.
- RNF05: Expiración automática de sesiones.

### Fiabilidad
- RNF06: Validación de datos.
- RNF07: Manejo uniforme de errores.

### Rendimiento
- RNF08: Tiempo de respuesta menor a 3 segundos.

### Usabilidad y compatibilidad
- RNF09: Interfaz intuitiva.
- RNF10: Compatibilidad con navegadores modernos.

### Idioma y disponibilidad
- RNF11: Idioma español.
- RNF12: Disponibilidad durante la jornada laboral.

### Persistencia y mantenimiento
- RNF13: Persistencia y respaldos.
- RNF14: Arquitectura modular y mantenible.

### Escalabilidad, portabilidad e interoperabilidad
- RNF15: Capacidad de crecimiento.
- RNF16: Compatibilidad de ejecución.
- RNF17: Documentación e integración de la API.

---

**Documento de requerimientos no funcionales de EquiManager.**
