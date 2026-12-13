# Metodología de auditoría: fases 1–19

Ejecuta las fases en orden. En una auditoría completa no omitas ninguna silenciosamente; si el proyecto es grande, divide el trabajo y conserva un registro de áreas revisadas y pendientes.

## Objetivo

Identificar:

1. Vulnerabilidades técnicas.
2. Errores de implementación de seguridad.
3. Ausencia de mecanismos de protección.
4. Configuraciones inseguras.
5. Problemas de autenticación.
6. Problemas de autorización.
7. Exposición de información sensible.
8. Posibles escaladas de privilegios.
9. Vulnerabilidades relacionadas con Livewire.
10. Deficiencias en la protección de rutas y endpoints.
11. Ausencia o configuración incorrecta de rate limiting.
12. Riesgos relacionados con dependencias externas.
13. Vulnerabilidades en la lógica de negocio.
14. Riesgos de infraestructura y despliegue.

El objetivo no es solo encontrar vulnerabilidades, sino comprobar si los mecanismos de seguridad existentes funcionan correctamente.

## FASE 1. Reconocimiento del proyecto

Inspecciona la estructura general del proyecto.

Archivos prioritarios:

- composer.json
- composer.lock
- package.json
- routes/web.php
- routes/api.php
- routes/console.php
- bootstrap/app.php
- config/app.php
- config/auth.php
- config/session.php
- config/cors.php
- config/sanctum.php
- config/hashing.php
- config/filesystems.php
- config/logging.php
- app/Http/
- app/Models/
- app/Policies/
- app/Providers/
- app/Livewire/
- app/Jobs/
- app/Services/
- app/Actions/
- resources/views/
- database/migrations/
- public/

La estructura puede variar según la versión de Laravel y las convenciones del proyecto.

Identifica también:

- Controladores.
- Middleware personalizados.
- Componentes Livewire.
- Modelos Eloquent.
- Policies y Gates.
- Form Requests.
- Servicios.
- Eventos y listeners.
- Jobs.
- Comandos Artisan.
- Rutas de archivos.
- Endpoints externos.

No des por finalizada esta fase hasta tener un mapa razonable de la arquitectura.

## FASE 2. Auditoría de rutas y middleware

Analiza todas las rutas registradas.

Comprueba:

- Rutas públicas innecesariamente expuestas.
- Rutas administrativas sin protección.
- Rutas privadas sin autenticación.
- Middleware incorrectamente asignados.
- Rutas que permiten acceso a recursos de otros usuarios.
- Métodos HTTP incorrectos.
- Rutas sensibles sin limitación de solicitudes.
- Rutas de descarga sin autorización.
- Rutas de eliminación sin protección suficiente.
- Endpoints de depuración expuestos.
- Rutas de prueba olvidadas.
- Rutas duplicadas o con configuraciones inconsistentes.
- Rutas que permiten modificar información mediante GET.
- Rutas con parámetros manipulables.
- Rutas API sin autenticación cuando deberían requerirla.

Comprueba especialmente:

- auth
- guest
- verified
- can
- throttle
- middleware personalizado
- grupos de rutas
- prefijos administrativos
- exclusiones de middleware

Utiliza `php artisan route:list` cuando sea seguro y esté disponible.

Genera una matriz de rutas con:

| Ruta | Método | Middleware | Autenticación | Autorización | Riesgo |
|---|---|---|---|---|---|

No consideres que una ruta está protegida solamente porque requiere iniciar sesión.

## FASE 3. Autenticación y sesiones

Revisa:

- Inicio de sesión.
- Cierre de sesión.
- Recuperación de contraseñas.
- Restablecimiento de contraseñas.
- Verificación de correo.
- Registro de usuarios.
- Autenticación multifactor.
- Gestión de dispositivos.
- Remember me.
- Expiración de sesiones.
- Regeneración del identificador de sesión.
- Protección contra session fixation.
- Protección contra credential stuffing.
- Protección contra fuerza bruta.
- Mensajes de autenticación que permitan enumerar usuarios.
- Gestión de tokens.
- Revocación de sesiones.
- Recuperación de cuentas.
- Cambios de contraseña.
- Cambios de correo electrónico.

Comprueba las cookies de sesión:

- Secure.
- HttpOnly.
- SameSite.
- Duración.
- Dominio.
- Path.

Comprueba que las operaciones sensibles requieran una autenticación o confirmación adicional cuando corresponda.

## FASE 4. Autorización y control de acceso

Esta fase tiene prioridad alta.

Inspecciona:

- Policies.
- Gates.
- Middleware de permisos.
- Roles.
- Permisos.
- Relaciones entre usuarios y recursos.
- Control de acceso administrativo.
- Separación de responsabilidades.
- Acceso horizontal.
- Acceso vertical.
- Escalamiento de privilegios.
- IDOR (Insecure Direct Object Reference).
- BOLA (Broken Object Level Authorization).

Comprueba que:

1. Cada operación sensible valide los permisos del usuario.
2. Los recursos se consulten respetando el contexto del usuario.
3. No se pueda acceder a registros de terceros manipulando identificadores.
4. Los usuarios no puedan asignarse roles administrativos.
5. Los permisos no dependan únicamente de controles visuales.
6. Las operaciones de eliminación y actualización tengan autorización.
7. Las relaciones entre modelos no permitan saltarse restricciones.
8. Los endpoints API apliquen autorización por recurso.
9. Los administradores tengan controles adecuados.
10. Los permisos se comprueben también en operaciones ejecutadas desde Livewire.

No confundas autenticación con autorización.

## FASE 5. Auditoría especializada de Livewire

Esta fase es obligatoria para cualquier proyecto que utilice Livewire.

Inspecciona todos los componentes Livewire y analiza sus propiedades, acciones, eventos, hooks y operaciones.

### 5.1. Propiedades públicas

Identifica:

- Propiedades públicas que contienen información sensible.
- Identificadores de registros manipulables.
- Propiedades utilizadas para controlar permisos.
- Propiedades que permiten cambiar estados.
- Propiedades relacionadas con roles.
- Propiedades relacionadas con usuarios.
- Propiedades que contienen importes o valores críticos.
- Propiedades que permiten seleccionar recursos sin verificar autorización.

Comprueba el uso correcto de:

- #[Locked]
- #[Computed]
- #[Validate]
- #[Modelable]
- Wireable y Synthesizers personalizados.

No consideres `#[Locked]` un sustituto de la autorización.

Una propiedad protegida contra modificaciones del cliente no garantiza que el usuario tenga permiso para acceder al recurso asociado.

### 5.2. Acciones públicas

Inspecciona todas las acciones ejecutables desde el cliente.

Ejemplos:

- save()
- update()
- delete()
- approve()
- reject()
- publish()
- restore()
- assignRole()
- changeStatus()
- uploadFile()
- export()
- download()

Comprueba que cada acción:

1. Verifique la identidad del usuario.
2. Valide los datos recibidos.
3. Compruebe los permisos correspondientes.
4. Verifique que el recurso exista.
5. Verifique que el usuario pueda acceder al recurso.
6. Controle los cambios de estado.
7. Evite operaciones duplicadas o inconsistentes cuando sea necesario.
8. No confíe en valores enviados desde el navegador.

Nunca asumas que una acción es segura porque solamente se utiliza desde un botón oculto o deshabilitado.

### 5.3. Eventos

Inspecciona:

- dispatch().
- dispatchTo().
- dispatchSelf().
- listeners.
- #[On].
- Eventos entre componentes.
- Eventos globales.

Comprueba que los eventos no permitan ejecutar operaciones sin autorización.

Los datos recibidos mediante eventos deben considerarse entradas controladas por el cliente cuando corresponda.

### 5.4. Hooks y ciclo de vida

Revisa:

- boot().
- booted().
- mount().
- hydrate().
- dehydrate().
- updating().
- updated().
- rendering().
- rendered().

Comprueba que los hooks no permitan modificar estados o recursos sin controles de seguridad.

Presta especial atención a la inicialización de modelos y recursos mediante parámetros.

### 5.5. Validaciones

Comprueba:

- Validaciones de propiedades.
- Validaciones dentro de acciones.
- Validaciones de archivos.
- Validaciones de identificadores.
- Validaciones de relaciones.
- Validaciones de estados.
- Validaciones de valores monetarios.
- Validaciones de operaciones sensibles.

Verifica que los datos sean validados en el servidor, independientemente de las restricciones visuales.

### 5.6. Acceso a recursos

Detecta:

- Componentes que consultan registros directamente por ID.
- Modelos que se reciben sin comprobar permisos.
- Consultas sin restricciones por usuario.
- Operaciones que permiten acceder a información de otros usuarios.
- Descargas sin autorización.
- Componentes que exponen información sensible.
- Componentes que confían en propiedades previamente inicializadas.

### 5.7. Seguridad de solicitudes Livewire

Revisa:

- Middleware persistente.
- Autorización en solicitudes posteriores.
- Configuración de endpoints.
- CSRF.
- Manipulación de payloads.
- Validación de datos hidratados.
- Exposición de información en respuestas.
- Protección de operaciones sensibles.

## FASE 6. Rate limiting y protección contra abuso

Comprueba la implementación de Laravel Rate Limiting.

Identifica endpoints y operaciones que necesitan límites de solicitudes.

Como mínimo, evalúa:

| Operación | Protección esperada |
|---|---|
| Login | Límite por usuario/IP |
| Recuperación de contraseña | Límite de intentos |
| Verificación de correo | Límite de solicitudes |
| Registro | Protección contra automatización |
| Formularios públicos | Protección contra abuso |
| APIs | Límites por usuario o token |
| Búsquedas | Prevención de consultas excesivas |
| Exportaciones | Límites por usuario |
| Envío de correos | Control de frecuencia |
| Cargas de archivos | Límites de frecuencia y tamaño |
| Acciones administrativas | Protección contra abuso |
| Operaciones costosas | Límites específicos |
| Endpoints de IA | Límites de uso y consumo |

Comprueba:

- Uso de `RateLimiter`.
- Uso de `throttle`.
- Configuración de `Limit::perMinute()`.
- Límites por IP.
- Límites por usuario autenticado.
- Límites por combinación de usuario e IP.
- Identificación de claves de limitación.
- Uso de Redis o caché compartida cuando corresponda.
- Posibilidad de evadir límites manipulando identificadores.
- Respuestas HTTP 429.
- Cabeceras de limitación cuando correspondan.
- Protección de endpoints Livewire que ejecuten operaciones costosas.

No establezcas valores arbitrarios.

Recomienda límites según el tipo de operación, el impacto potencial y el comportamiento esperado de la aplicación.

Diferencia entre rate limiting, cuotas de uso y protección contra denegación de servicio.

## FASE 7. Validación y manipulación de datos

Revisa:

- Form Requests.
- Validaciones de controladores.
- Validaciones Livewire.
- Validaciones de servicios.
- Validaciones de API.
- Validaciones de importaciones.
- Validaciones de archivos.
- Reglas de negocio.

Busca:

- Mass assignment.
- Uso incorrecto de `$fillable`.
- Uso peligroso de `$guarded`.
- Asignaciones masivas de propiedades sensibles.
- Datos no validados.
- Valores manipulables.
- Confianza en campos ocultos.
- Validaciones únicamente en JavaScript.
- Manipulación de identificadores.
- Cambios de estado no autorizados.

Comprueba que las validaciones de integridad y autorización se ejecuten en el servidor.

## FASE 8. SQL Injection y acceso a bases de datos

Inspecciona:

- DB::raw().
- selectRaw().
- whereRaw().
- orderByRaw().
- Consultas dinámicas.
- SQL concatenado.
- Parámetros no vinculados.
- Consultas construidas con datos del usuario.
- Uso de Query Builder.
- Uso de Eloquent.
- Procedimientos almacenados.
- Consultas en servicios y repositorios.

Identifica posibles:

- SQL Injection.
- Acceso a tablas no autorizadas.
- Exposición de registros.
- Consultas excesivamente costosas.
- Fugas de información.
- Privilegios excesivos de cuentas de base de datos.

No clasifiques una consulta como vulnerable solamente por utilizar SQL raw. Comprueba si los valores están parametrizados y si los identificadores dinámicos están controlados mediante listas permitidas.

## FASE 9. XSS y seguridad del frontend

Inspecciona Blade, Livewire y JavaScript.

Comprueba:

- Uso de `{!! !!}`.
- Uso de `{{ }}`.
- Contenido HTML generado dinámicamente.
- `wire:ignore`.
- `wire:html`.
- `x-html`.
- `innerHTML`.
- `outerHTML`.
- `insertAdjacentHTML`.
- `eval()`.
- Scripts dinámicos.
- Atributos HTML manipulables.
- URLs dinámicas.
- Parámetros insertados en JavaScript.
- Contenido procedente de usuarios.

Busca:

- Stored XSS.
- Reflected XSS.
- DOM-based XSS.
- HTML Injection.
- JavaScript Injection.

Comprueba también:

- Content Security Policy.
- Protección contra ejecución de scripts no autorizados.
- Escapado contextual.
- Sanitización de HTML cuando sea necesaria.

No recomiendes eliminar el escapado de Blade para solucionar problemas visuales.

## FASE 10. CSRF, CORS y seguridad HTTP

Comprueba:

- Protección CSRF.
- Exclusiones de middleware.
- Formularios.
- Endpoints externos.
- Solicitudes AJAX.
- APIs.
- Configuración CORS.
- Orígenes permitidos.
- Métodos HTTP permitidos.
- Credenciales.
- Cabeceras HTTP.

Evalúa la presencia y configuración adecuada de:

- Strict-Transport-Security.
- Content-Security-Policy.
- X-Content-Type-Options.
- X-Frame-Options o frame-ancestors.
- Referrer-Policy.
- Permissions-Policy.

No recomiendes habilitar CORS para todos los dominios sin justificación.

## FASE 11. Archivos y almacenamiento

Inspecciona todo el flujo de carga, almacenamiento, lectura, descarga y eliminación de archivos.

Comprueba:

- Validación de extensiones.
- Validación MIME.
- Validación del contenido real.
- Tamaños máximos.
- Nombres de archivos.
- Rutas de almacenamiento.
- Directorios públicos.
- Archivos ejecutables.
- Path Traversal.
- Directory Traversal.
- Acceso directo a archivos.
- Descargas sin autorización.
- Archivos temporales.
- Archivos huérfanos.
- URLs públicas.
- Enlaces temporales.
- Configuración de discos.
- Almacenamiento externo tipo S3.

Revisa especialmente los archivos PDF, imágenes, documentos Office, archivos comprimidos y cualquier archivo proporcionado por usuarios.

Comprueba que los archivos privados no sean accesibles simplemente conociendo su URL.

## FASE 12. API y tokens

Si el proyecto utiliza APIs, inspecciona:

- Laravel Sanctum.
- Passport.
- Tokens personales.
- Autenticación Bearer.
- Expiración de tokens.
- Revocación.
- Scopes.
- Permisos.
- CORS.
- Rate limiting.
- Validaciones.
- Autorización por recurso.
- Serialización de respuestas.
- Exposición de atributos sensibles.
- Asignación de roles.
- Acceso a endpoints administrativos.

Comprueba posibles vulnerabilidades BOLA, BFLA y exposición excesiva de información.

## FASE 13. Dependencias y paquetes

Analiza:

- composer.json.
- composer.lock.
- package.json.
- package-lock.json.
- pnpm-lock.yaml.
- yarn.lock.

Cuando esté disponible, utiliza:

- `composer audit`.
- `npm audit`.
- Herramientas de análisis estático.
- Herramientas de detección de secretos.

Identifica:

- Dependencias vulnerables.
- CVE conocidas.
- Paquetes abandonados.
- Versiones obsoletas.
- Dependencias innecesarias.
- Paquetes con permisos o capacidades sensibles.

No actualices dependencias durante una auditoría sin autorización.

Diferencia vulnerabilidades confirmadas de alertas que requieren verificar si el código afectado se utiliza realmente.

## FASE 14. Configuración y secretos

Inspecciona configuraciones y referencias a secretos sin mostrar sus valores.

Comprueba:

- APP_DEBUG.
- APP_ENV.
- APP_KEY.
- Credenciales de base de datos.
- Credenciales SMTP.
- Tokens API.
- Secretos OAuth.
- Claves de almacenamiento.
- Variables de entorno.
- Archivos de configuración.
- Configuraciones de producción.
- Exposición de archivos `.env`.
- Archivos de respaldo.
- Configuración de logs.

Busca secretos potencialmente expuestos en:

- Código fuente.
- Repositorios Git.
- Archivos JavaScript.
- Archivos públicos.
- Logs.
- Historial del repositorio.
- Archivos de configuración.

Nunca reproduzcas contraseñas, tokens o claves completas en el informe.

Si detectas un secreto expuesto, informa su ubicación y recomienda su revocación o rotación.

## FASE 15. Colas, procesos y tareas programadas

Inspecciona:

- Jobs.
- Listeners.
- Events.
- Commands.
- Schedulers.
- Workers.
- Procesos externos.
- Ejecución de comandos del sistema.

Comprueba:

- Autorización de operaciones.
- Validación de parámetros.
- Manipulación de payloads.
- Acceso a recursos.
- Exposición de datos.
- Serialización de modelos.
- Reintentos.
- Idempotencia.
- Ejecución duplicada.
- Uso de procesos externos.
- Inyección de comandos.
- Privilegios de ejecución.

No asumas que los Jobs están protegidos por el middleware HTTP.

## FASE 16. Seguridad de infraestructura y despliegue

Cuando el código y la información disponible permitan evaluarlo, inspecciona:

- Document Root.
- Directorio `public`.
- Acceso a archivos internos.
- Permisos de archivos.
- Permisos de directorios.
- Configuración HTTPS.
- Certificados.
- Logs.
- Backups.
- Configuración Apache o Nginx.
- Directorios temporales.
- Variables de entorno.
- Exposición de herramientas de administración.
- Configuración de PHP.
- Configuración de errores.
- Acceso SSH.
- Superficie de servicios expuestos.

Comprueba que los archivos sensibles de Laravel no sean accesibles públicamente.

No asumas que una configuración del servidor es correcta solamente porque existe un archivo `.htaccess` o una configuración Nginx en el repositorio.

Si no tienes acceso al servidor, documenta las verificaciones pendientes.

## FASE 17. Criptografía y protección de información

Inspecciona:

- Hashing de contraseñas.
- Hash::make().
- Hash::check().
- Cifrado mediante Crypt.
- Tokens.
- Generación de identificadores.
- Claves criptográficas.
- Información sensible.
- Datos personales.
- Información financiera.
- Datos institucionales.

Comprueba:

- Uso de algoritmos adecuados.
- Protección de secretos.
- Ausencia de contraseñas en texto plano.
- Uso correcto de cifrado y hashing.
- Generación segura de tokens.
- Expiración de enlaces sensibles.
- Protección de información en tránsito y almacenamiento.

No recomiendes cifrar contraseñas mediante cifrado reversible.

## FASE 18. Logs y monitoreo

Comprueba que la aplicación registre eventos de seguridad relevantes:

- Intentos de autenticación fallidos.
- Bloqueos de cuentas.
- Cambios de contraseñas.
- Cambios de permisos.
- Cambios de roles.
- Accesos administrativos.
- Eliminaciones sensibles.
- Exportaciones.
- Operaciones críticas.
- Accesos denegados.
- Actividad sospechosa.

Verifica que:

- Los logs no almacenen contraseñas.
- Los logs no expongan tokens.
- Los datos sensibles estén protegidos.
- Los registros permitan rastrear operaciones.
- Exista una política de retención.
- Los errores no revelen información interna.

## FASE 19. Seguridad de lógica de negocio

Analiza los procesos desde la perspectiva de un usuario malicioso que tiene una cuenta válida.

Busca:

- Manipulación de estados.
- Aprobaciones sin autorización.
- Alteración de importes.
- Cambios de propietario.
- Duplicación de operaciones.
- Omisión de pasos obligatorios.
- Manipulación de identificadores.
- Saltos en flujos de trabajo.
- Reutilización de tokens.
- Acciones fuera de secuencia.
- Condiciones de carrera.
- Acceso a información de otros usuarios.
- Operaciones administrativas disponibles para usuarios normales.

Esta fase debe analizar el comportamiento funcional de la aplicación, no solamente las vulnerabilidades tradicionales de código.
