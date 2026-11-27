# Soporte de Salas · Documento del proyecto (versión 3)

**Asignatura:** Lógica y Programación (SIST0200) · Universidad Sergio Arboleda, Santa Marta
**Integrante:** Daniel Carvajalino
**Fecha:** 28 de noviembre de 2026

| | |
|---|---|
| Aplicación | https://dcarv.vercel.app |
| Repositorio | https://github.com/D4N1EL-11/Dcarv |
| Cuenta de prueba | `demo.profesor@ejemplo.com` · clave `SalasDemo2026` |

---

## 1. Qué problema resuelve y para quién

En las salas de cómputo de la universidad, cuando un equipo falla, el aviso suele quedarse en una conversación de pasillo o en un papel pegado a la pantalla. Nadie sabe con certeza cuántos equipos sirven antes de una clase, quién está atendiendo cada falla, ni qué computadores fallan una y otra vez.

**Soporte de Salas** reúne todo eso en una aplicación web:

- **Estudiantes y docentes** (cuenta de reporte) reportan la falla de un equipo en un minuto, con foto si quieren, y siguen su caso hasta que se cierra.
- **El personal de soporte técnico** (cuenta de soporte) mantiene el inventario de cada sala, recibe los casos con número consecutivo (`INC-0001`, `INC-0002`…), los asigna a un técnico, cambia el estado de los equipos y cierra los casos con la solución aplicada.
- **La coordinación** consulta el panel de disponibilidad y el informe mensual para decidir qué reparar o renovar.

## 2. Qué hace, pantalla por pantalla

Las capturas se tomaron el 26 de noviembre de 2026 en la aplicación publicada.

### 2.1 Acceso

**Iniciar sesión** (`/login`). Correo y contraseña. Muestra u oculta la contraseña y avisa si Bloq Mayús está activo. Tras 5 intentos fallidos seguidos con el mismo correo, el acceso espera 15 minutos.

![Iniciar sesión](capturas/01-login.png)

**Crear cuenta** (`/register`). Toda cuenta nueva nace como *cuenta de reporte*. Las de correo `@usa.edu.co` además dejan una solicitud de acceso de soporte, que un administrador aprueba o rechaza.

![Crear cuenta](capturas/02-registro.png)

### 2.2 Pantallas de la cuenta de reporte

**Reportar una falla** (`/soporte/reportar`). Se elige la sala y el equipo, se describe la falla, se adjunta una foto opcional y se elige el tipo (hardware, software, red, periféricos u otro). Al enviar, el caso recibe su número y el equipo pasa a "En reparación".

![Reportar una falla](capturas/10-reportar.png)

**Mis reportes** (`/soporte/mis-reportes`). Los casos que reportó la persona, con su estado. Al abrir uno ve la conversación con soporte y, cuando se cierra, la solución y la opción de calificar la atención de 1 a 5 estrellas.

![Mis reportes](capturas/11-mis-reportes.png)

**Avisos** (`/soporte/avisos`). La campana del menú: avisa cuando el caso se asigna, recibe un comentario o se cierra.

![Avisos](capturas/12-avisos.png)

**Guías de solución** (`/soporte/conocimiento`). Base de conocimiento con soluciones a fallas comunes ("El computador no enciende", "No hay conexión a internet"…), con búsqueda y votos de "¿le sirvió?".

![Guías](capturas/13-conocimiento.png)

**Mi cuenta** (`/soporte/cuenta`). Tipo de cuenta, cuándo vence la sesión, cambio de contraseña y cierre de sesión.

![Mi cuenta](capturas/14-cuenta.png)

**Ayuda y reglas** (`/soporte/ayuda`). Explica las reglas del sistema: estados, números de caso, alertas y reasignación.

![Ayuda](capturas/15-ayuda.png)

### 2.3 Pantallas de soporte

**Panel** (`/soporte`). Equipos disponibles (con porcentaje), en reparación, dados de baja e incidencias pendientes. Debajo: lo que requiere atención, la actividad de los últimos 30 días, el estado del inventario, los movimientos recientes, una tarjeta por sala y la tabla de equipos con filtros, cambio de estado y exportación a CSV.

![Panel](capturas/20-panel.png)

**Salas** (`/soporte/salas`). Crear, renombrar y eliminar salas (solo si están vacías), y registrar equipos uno a uno o varios a la vez (por ejemplo, PC-SALA1-01 a PC-SALA1-30).

![Salas](capturas/21-salas.png)

**Mapa de la sala** (`/soporte/mapa`). Cada equipo en su puesto, con el color de su estado. Los puestos se pueden reorganizar.

![Mapa](capturas/22-mapa.png)

**Incidencias** (`/soporte/incidencias`). Todos los casos, del más reciente al más antiguo, con pestañas por estado, búsqueda y filtros por sala, técnico, tipo y prioridad.

![Incidencias](capturas/23-incidencias.png)

**Ficha del caso** (`/soporte/incidencias/INC-0033`). La falla, sus detalles, la conversación con quien reportó, el recorrido del caso, la prioridad, los repuestos usados y las acciones de soporte (asignar y cerrar).

![Ficha del caso](capturas/24-ficha-caso.png)

**Ficha del equipo** (`/soporte/equipos/DEMO-A-01`). Hoja de vida del equipo: resumen, historial de incidencias, aviso de candidato a baja, traslado a otra sala e impresión.

![Ficha del equipo](capturas/34-ficha-equipo.png)

**Técnicos** (`/soporte/tecnicos`). Registrar, renombrar, activar y desactivar técnicos. Al desactivar uno, sus casos pasan al técnico con menos carga.

![Técnicos](capturas/25-tecnicos.png)

**Alertas** (`/soporte/alertas`). Equipos con 3 o más incidencias en 30 días (candidatos a baja), con opción de revisarlos o darlos de baja desde ahí.

![Alertas](capturas/26-alertas.png)

**Mantenimiento preventivo** (`/soporte/mantenimiento`). Frecuencia de revisión de cada sala, registro de cada revisión y estado Al día / Próximo / Vencido.

![Mantenimiento](capturas/27-mantenimiento.png)

**Repuestos** (`/soporte/repuestos`). Existencias de la bodega, mínimo y entradas. Las piezas usadas en un caso se descuentan solas.

![Repuestos](capturas/28-repuestos.png)

**Informe mensual** (`/soporte/informe`). Casos reportados y cerrados, tiempo de cierre, porcentaje a tiempo, qué falla más, resultados por sala y por técnico, y equipos con más fallas. Se imprime o se guarda como PDF.

![Informe mensual](capturas/29-informe.png)

**Analítica** (`/soporte/analitica`). Mapa de calor de reportes por día y hora, equipos con riesgo de falla y tendencia de cada sala.

![Analítica](capturas/30-analitica.png)

**Etiquetas QR** (`/soporte/etiquetas`). Una etiqueta por equipo para imprimir y pegar. Al escanearla se abre el formulario de reporte con ese equipo ya elegido.

![Etiquetas QR](capturas/31-etiquetas.png)

**Modo monitor** (`/monitor`). Pantalla sin menú para la oficina de soporte, con cifras grandes. Se actualiza cada 30 segundos.

![Modo monitor](capturas/33-monitor.png)

**Otras funciones sin captura propia:**

- **Búsqueda global:** Ctrl+K o "/" encuentra equipos, casos, salas y técnicos.
- **Registro de cambios** (`/soporte/actividad`): quién hizo qué y cuándo. No se incluye captura porque muestra correos de otras personas.
- **Cuentas y roles** (`/soporte/usuarios`), solo para administradores: aprobar solicitudes de soporte y cambiar roles.
- **Reasignación automática:** un trabajo programado diario en Vercel pasa a otro técnico los casos con más de 5 días sin cambios.
- **App instalable (PWA):** se puede instalar en el celular o el computador.

**Vista de celular.** Toda la aplicación se adapta a pantallas pequeñas.

<img src="capturas/40-celular-panel.png" alt="Panel en celular" width="300">

## 3. Con qué está hecha y por qué

| Herramienta | Para qué | Por qué la elegimos |
|---|---|---|
| **TypeScript** | Lenguaje de todo el proyecto | Los tipos detectan errores antes de ejecutar y el mismo lenguaje sirve en el navegador y en el servidor. |
| **Next.js 15 (React 19)** | Páginas y API en un solo proyecto | Las páginas se generan en el servidor (cargan rápido y no exponen la base de datos), y las rutas `/api` viven en el mismo repositorio. |
| **Tailwind CSS 4** | Estilos | Diseño consistente (tema oscuro con dorado, adaptado a celular) sin escribir hojas de estilo largas. |
| **Supabase** | Base de datos Postgres, autenticación y almacenamiento de fotos | Da las tres cosas en un servicio gratuito, con Postgres real (transacciones, restricciones, secuencias). |
| **pg** (node-postgres) | Consultas SQL desde el servidor | SQL parametrizado y transacciones para que reportar una falla y cambiar el estado del equipo ocurran juntos o no ocurran. |
| **Zod** | Validación de datos | Cada formulario y cada petición a la API se valida con el mismo esquema. |
| **jose** | Firma de la sesión (JWT) | Funciona en el middleware de Next.js (Edge), donde no hay librerías de Node. |
| **Vercel** | Publicación | Se conecta al repositorio de GitHub: cada push a `main` publica la nueva versión. También ejecuta la tarea programada diaria. |
| **Vitest y Playwright** | Pruebas | 168 pruebas unitarias de las reglas de negocio y pruebas de extremo a extremo en el navegador. |

**De la idea inicial a lo construido.** El primer plan guardaba los datos en un archivo `datos.json` con Flask (Python). Vercel no conserva archivos entre peticiones, así que pasamos a Postgres en Supabase. Mantuvimos la separación del plan original en tres capas: datos (`src/lib/datos/`), reglas de negocio (`src/lib/reglas/`, que se prueban sin base de datos) y web (`src/app/`).

## 4. Cómo funciona el login y dónde quedan los datos

### Login

1. La persona escribe correo y contraseña en `/login`. El navegador los envía a `POST /api/auth/login`.
2. El servidor los comprueba con **Supabase Auth**. Supabase guarda la contraseña cifrada; la aplicación nunca la ve guardada.
3. Si son correctos, el servidor lee el **rol** de la cuenta en la tabla `users`:
   - `viewer`: cuenta de reporte.
   - `editor`: soporte técnico.
   - `admin`: administrador.
4. El servidor crea un **token JWT** firmado con una clave secreta (`JWT_SECRET`, solo en Vercel) y lo guarda en la cookie `dcarv_session`, marcada *HttpOnly*: el JavaScript de la página no puede leerla. La sesión dura 24 horas.
5. En cada página, el **middleware** verifica la firma del token. Sin sesión, redirige al login. Sin permiso, redirige a una página permitida.
6. Las rutas de la API vuelven a comprobar el rol en la base de datos antes de cada acción. Si un administrador cambia el rol de alguien, el cambio aplica de inmediato.

Además:

- **Freno a la fuerza bruta:** 5 intentos fallidos seguidos bloquean ese correo 15 minutos.
- **Correos institucionales:** como el correo no se verifica, un correo `@usa.edu.co` no da permisos por sí solo. Abre una solicitud que un administrador revisa.

### Dónde quedan los datos

- **Postgres en Supabase**: salas, equipos, incidencias, técnicos, comentarios, avisos, mantenimientos, repuestos, calificaciones, guías, registro de cambios y cuentas. La estructura está en `supabase/migrations/` (18 migraciones SQL que se aplican con `npm run db:migrar`).
- **Supabase Storage**: las fotos de las fallas, en un bucket **privado**. Se muestran con enlaces firmados que vencen en pocos minutos.
- **Seguridad de la base**: las tablas tienen RLS activo y sin permisos para las claves públicas. Solo el servidor de la aplicación puede leerlas y escribirlas.
- **Credenciales**: las claves viven en las variables de entorno de Vercel, nunca en el repositorio.

## 5. Qué quedó por fuera y qué seguiría

**Construido, pero no activado en la versión publicada.** El código existe y tiene pruebas, pero falta configurar una clave en Vercel:

- **Asistente con IA (Claude).** Sugiere el tipo de falla al reportar, propone soluciones a partir de casos parecidos y resume el caso. Falta la clave `ANTHROPIC_API_KEY`, que tiene costo por uso.
- **Notificaciones push** al celular o al escritorio. Faltan las claves VAPID.
- **Inicio de sesión con la cuenta institucional** (Microsoft o Google). Hay que habilitar el proveedor en Supabase.

**Limitaciones conocidas:**

- **Recuperación de contraseña por correo.** Sin un dominio propio verificado en el servicio de correo (Resend), los correos solo llegan a la dirección del dueño de la cuenta de Resend.
- **Correo no verificado al registrarse.** Por eso los permisos de soporte los aprueba un administrador.

**Lo que seguiría con más tiempo:**

1. Activar las tres funciones anteriores y un dominio de correo propio, para que la recuperación de contraseña llegue a cualquier persona.
2. Probar la aplicación con una sala real durante un semestre y ajustar las reglas (por ejemplo, el umbral de 3 fallas en 30 días para las alertas).
3. Conectar el inventario con el sistema de activos fijos de la universidad.
4. Reportes por horario de clase, para cruzar las fallas con el uso de cada sala.
