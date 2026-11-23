
# Historias de usuario — EquiManager

Las historias de usuario describen las funcionalidades del sistema desde la perspectiva de cada uno de los roles del centro ecuestre.

**Formato:** Como [rol], quiero [acción] para [beneficio].

**Prioridad MoSCoW:**
- **M:** Debe tener.
- **S:** Debería tener.
- **C:** Podría tener.

## 1. Acceso y cuenta

### HU01 — Iniciar sesión (M)

Como usuario del centro, quiero iniciar sesión con mi correo y contraseña para acceder a las funciones de mi rol.

**Criterios de aceptación:**
- Con credenciales correctas entro al sistema y veo solo los módulos de mi rol.
- Con credenciales incorrectas o cuenta desactivada se muestra un mensaje de error y no se accede.
- Si la sesión expira, el sistema me pide iniciar sesión de nuevo.

### HU02 — Acceso restringido por rol (M)

Como administrador, quiero que cada rol vea y modifique solo lo que le corresponde para proteger la información.

**Criterios de aceptación:**
- Si intento una acción que mi rol no permite, el sistema muestra "acceso restringido".
- En los módulos donde mi rol solo consulta, no puedo crear, editar ni eliminar.

### HU03 — Cambiar mi contraseña (M)

Como usuario, quiero cambiar mi contraseña para mantener mi cuenta segura.

**Criterios de aceptación:**
- Debo indicar mi contraseña actual; la nueva debe tener al menos 8 caracteres.

## 2. Administración

### HU04 — Gestionar usuarios (M)

Como administrador, quiero crear, editar, desactivar y eliminar usuarios y asignarles un rol para controlar quién accede al sistema.

**Criterios de aceptación:**
- El correo no puede repetirse.
- No puedo desactivarme ni cambiarme el rol a mí mismo.
- Un usuario desactivado pierde el acceso de inmediato.

## 3. Caballos

### HU05 — Registrar caballos (M)

Como administrador, quiero registrar, editar y eliminar caballos para mantener su ficha actualizada.

**Criterios de aceptación:**
- Se guardan los datos obligatorios (nombre, raza, sexo); el chip no puede repetirse.
- Si el caballo tiene planes asociados, no se elimina y se ofrece darlo de baja (inactivo).

### HU06 — Consultar caballos y su estado (M)

Como usuario del sistema, quiero buscar caballos y ver su estado general para saber si están aptos para trabajar.

**Criterios de aceptación:**
- Puedo filtrar por estado y buscar por nombre o raza.

### HU07 — Actualizar el estado de un caballo (M)

Como veterinario, quiero cambiar el estado de un caballo (por ejemplo, a "en tratamiento") para que el equipo lo sepa de inmediato.

## 4. Jinetes

### HU08 — Gestionar jinetes (M)

Como administrador, quiero registrar y editar jinetes, y vincularlos opcionalmente a un usuario, para llevar el control de quiénes participan.

**Criterios de aceptación:**
- El documento no puede repetirse.
- Solo se puede vincular un usuario con rol JINETE que no esté vinculado a otro jinete.

### HU09 — Consultar mi perfil (M)

Como jinete, quiero ver mi perfil para verificar mis datos y nivel.

## 5. Entrenamiento

### HU10 — Crear planes de entrenamiento (M)

Como entrenador, quiero crear un plan y asignarlo a un jinete y un caballo para organizar el trabajo.

**Criterios de aceptación:**
- No puedo asignar un caballo que esté en tratamiento, en descanso o inactivo.
- La fecha de fin no puede ser anterior a la de inicio.

### HU11 — Registrar sesiones (M)

Como entrenador, quiero registrar el resultado de cada sesión (fecha, duración, desempeño, observaciones) para hacer seguimiento del progreso.

**Criterios de aceptación:**
- Solo puedo registrar sesiones en planes activos.

### HU12 — Consultar mis planes y sesiones (M)

Como jinete, quiero ver mis planes de entrenamiento y mis sesiones para saber qué debo hacer y cómo voy.

**Criterios de aceptación:**
- Solo veo mis propios planes y sesiones.

## 6. Salud

### HU13 — Registrar controles veterinarios (M)

Como veterinario, quiero registrar revisiones, vacunas, desparasitaciones y tratamientos con su diagnóstico y fecha del próximo control para mantener el historial clínico.

### HU14 — Ver alertas de controles pendientes (S)

Como veterinario, quiero ver los controles que vencen en los próximos días para no olvidar vacunas ni revisiones.

### HU15 — Consultar la salud de los caballos (M)

Como entrenador o cuidador, quiero consultar los controles veterinarios para ajustar el trabajo y la alimentación.

## 7. Alimentación y actividades

### HU16 — Gestionar la alimentación (M)

Como cuidador, quiero definir qué come cada caballo, en qué cantidad y a qué hora para asegurar una dieta adecuada.

### HU17 — Programar actividades (M)

Como entrenador o cuidador, quiero programar clases, paseos, competencias y descansos para organizar el calendario del centro.

**Criterios de aceptación:**
- Una actividad puede vincular un caballo y un jinete.
- Cada jinete ve en su calendario solo las actividades en las que participa.

## 8. Estadísticas

### HU18 — Ver el panel de estadísticas (S)

Como administrador, quiero ver cuántos caballos hay por estado, los planes activos, el desempeño reciente y los controles pendientes para tomar decisiones.

---

**Documento de historias de usuario de EquiManager.**
