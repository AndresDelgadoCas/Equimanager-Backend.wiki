
# Requerimientos funcionales — EquiManager

**Proyecto:** sistema web de gestión para un centro ecuestre (uso interno de la empresa).

**Prioridad (MoSCoW):**
- **M:** Debe tener.
- **S:** Debería tener.
- **C:** Podría tener.

## 1. Roles del sistema

| Rol | Descripción |
|---|---|
| ADMIN | Administra usuarios y todos los módulos. |
| ENTRENADOR | Planifica entrenamientos y registra sesiones; programa actividades. |
| VETERINARIO | Registra controles de salud y actualiza el estado de los caballos. |
| CUIDADOR | Gestiona la alimentación y las actividades diarias. |
| JINETE | Consulta sus planes, sesiones y actividades. |

## 2. Requerimientos funcionales

| ID | Requerimiento | Roles | Prioridad |
|---|---|---|---|
| RF01 | El sistema permitirá iniciar sesión con correo y contraseña y mantendrá la sesión mediante un token con vencimiento. | Todos | M |
| RF02 | Cada usuario solo podrá acceder a los módulos y acciones permitidos para su rol; lo demás responderá "acceso restringido". | Todos | M |
| RF03 | Cada usuario podrá consultar sus datos y cambiar su propia contraseña. | Todos | M |
| RF04 | El administrador podrá crear, consultar, editar, desactivar y eliminar usuarios, y asignarles un rol. | ADMIN | M |
| RF05 | El administrador podrá registrar, consultar, editar y eliminar caballos (nombre, raza, sexo, color, fecha de nacimiento, peso, chip, estado, observaciones). | ADMIN | M |
| RF06 | Todos los roles podrán consultar y buscar caballos por estado, nombre o raza. | Todos | M |
| RF07 | El administrador y el veterinario podrán cambiar el estado de un caballo (saludable, en tratamiento, en descanso, inactivo). | ADMIN, VETERINARIO | M |
| RF08 | El administrador podrá registrar, consultar, editar y eliminar jinetes y vincularlos opcionalmente a un usuario con rol JINETE. | ADMIN | M |
| RF09 | Entrenador y cuidador podrán consultar y buscar jinetes; el jinete podrá ver su propio perfil. | ENTRENADOR, CUIDADOR, JINETE | M |
| RF10 | Se podrán crear, consultar, editar y eliminar planes de entrenamiento asignados a un jinete y un caballo. El jinete solo verá los suyos. | ADMIN, ENTRENADOR (JINETE consulta) | M |
| RF11 | Se podrán registrar, consultar, editar y eliminar sesiones de entrenamiento (fecha, duración, desempeño 1–5, observaciones). El jinete solo verá las suyas. | ADMIN, ENTRENADOR (JINETE consulta) | M |
| RF12 | Se podrán registrar, consultar, editar y eliminar controles veterinarios (revisión, vacuna, desparasitación, tratamiento): diagnóstico, tratamiento y fecha del próximo control. | ADMIN, VETERINARIO | M |
| RF13 | Entrenador y cuidador podrán consultar los controles veterinarios para conocer el estado de salud de los caballos. | ENTRENADOR, CUIDADOR | M |
| RF14 | El sistema listará los controles pendientes en los próximos N días (alertas de vacunas y revisiones). | ADMIN, ENTRENADOR, VETERINARIO, CUIDADOR | S |
| RF15 | Se podrá gestionar la alimentación de cada caballo (alimento, cantidad, unidad, horario, observaciones). Entrenador y veterinario solo consultan. | ADMIN, CUIDADOR | M |
| RF16 | Se podrán programar, consultar, editar y eliminar actividades (clases, paseos, competencias, descansos) vinculadas a caballos y jinetes. El jinete solo verá las suyas. | ADMIN, ENTRENADOR, CUIDADOR | M |
| RF17 | El sistema mostrará estadísticas generales: caballos por estado, jinetes activos, planes activos, sesiones y desempeño promedio de los últimos 30 días, controles y actividades próximos. | ADMIN, ENTRENADOR, VETERINARIO, CUIDADOR | S |
| RF18 | Los listados permitirán filtrar por los criterios principales de cada módulo (estado, texto, fechas, caballo, jinete, tipo). | Según módulo | S |
| RF19 | El sistema permitirá exportar reportes en PDF o Excel. | ADMIN | C |

## 3. Matriz de permisos por rol

**Leyenda:**
- ✏️ = crear, editar y eliminar.
- 👁️ = solo consulta.
- — = acceso restringido.

| Módulo | ADMIN | ENTRENADOR | VETERINARIO | CUIDADOR | JINETE |
|---|:---:|:---:|:---:|:---:|:---:|
| Usuarios y roles | ✏️ | — | — | — | — |
| Caballos | ✏️ | 👁️ | 👁️ + estado | 👁️ | 👁️ |
| Jinetes | ✏️ | 👁️ | — | 👁️ | 👁️ solo su perfil |
| Planes de entrenamiento | ✏️ | ✏️ | — | — | 👁️ solo los suyos |
| Sesiones de entrenamiento | ✏️ | ✏️ | — | — | 👁️ solo las suyas |
| Controles veterinarios | ✏️ | 👁️ | ✏️ | 👁️ | — |
| Alimentación | ✏️ | 👁️ | 👁️ | ✏️ | — |
| Actividades | ✏️ | ✏️ | 👁️ | ✏️ | 👁️ solo las suyas |
| Estadísticas | 👁️ | 👁️ | 👁️ | 👁️ | — |

## 4. Reglas de negocio

| ID | Regla |
|---|---|
| RN01 | No se puede asignar un plan activo a un caballo que esté en tratamiento, en descanso o inactivo. |
| RN02 | Las sesiones de entrenamiento solo se registran en planes activos. |
| RN03 | El correo de usuario, el documento del jinete y el chip del caballo no pueden repetirse. |
| RN04 | No se puede eliminar un registro que tenga datos relacionados; se debe dar de baja o desactivar. |
| RN05 | Un usuario no puede desactivarse, eliminarse ni cambiarse el rol a sí mismo. |
| RN06 | Un jinete solo puede iniciar sesión si está vinculado a un usuario con rol JINETE, y solo ve sus propios datos. |
| RN07 | Las fechas deben ser coherentes (fin ≥ inicio; próximo control ≥ fecha del control). |
| RN08 | Un usuario desactivado pierde el acceso de inmediato. |

---
**Documento de requerimientos funcionales de EquiManager.**
