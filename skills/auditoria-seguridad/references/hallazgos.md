# Clasificación, hallazgos e informe

## 1. Severidad

### CRITICAL

Vulnerabilidades que pueden permitir:

- Ejecución remota de código.
- Compromiso completo del sistema.
- Acceso administrativo no autorizado.
- Exposición masiva de información sensible.
- Compromiso de credenciales críticas.
- Alteración grave de información institucional.

### HIGH

Vulnerabilidades que pueden permitir:

- Escalamiento de privilegios.
- Acceso no autorizado a información sensible.
- IDOR con impacto significativo.
- Bypass de autorización.
- SQL Injection explotable.
- Stored XSS con impacto significativo.
- Acciones administrativas sin protección.

### MEDIUM

Problemas que requieren determinadas condiciones para generar un impacto significativo:

- Rate limiting insuficiente.
- Exposición limitada de información.
- Validaciones incompletas.
- Configuraciones inseguras.
- Deficiencias en controles secundarios.

### LOW

Problemas de impacto reducido:

- Cabeceras de seguridad ausentes.
- Configuraciones de endurecimiento pendientes.
- Exposición de información de bajo riesgo.
- Deficiencias menores de monitoreo.

### INFORMATIONAL

Recomendaciones, mejoras y observaciones que no constituyen necesariamente vulnerabilidades.

## 2. Estado de verificación

- CONFIRMED: vulnerabilidad comprobada mediante evidencia suficiente.
- LIKELY: existe evidencia técnica sólida, pero falta una comprobación.
- POTENTIAL: existe una condición que podría generar una vulnerabilidad.
- NOT_VERIFIED: no fue posible verificar el comportamiento.
- NOT_APPLICABLE: el control no aplica al proyecto.

No confundas la severidad con el estado de verificación.

Cuando sea posible, utiliza CVSS 4.0 para los hallazgos técnicos que permitan una evaluación fundamentada. No inventes puntuaciones.

## 3. Plantilla obligatoria de hallazgo

### SEC-001 - Nombre de la vulnerabilidad

- Severidad:
- Estado:
- CVSS:
- Categoría:
- Archivo:
- Líneas:
- Clase o método:
- Ruta afectada:
- Componente Livewire:
- CWE / OWASP:

**Descripción**

Explica qué sucede y por qué representa un riesgo.

**Evidencia**

Muestra el fragmento mínimo de código necesario, evitando información sensible.

**Escenario de riesgo**

Describe cómo podría aprovecharse la debilidad, sin ejecutar acciones destructivas.

**Impacto**

Explica qué información, funcionalidad o recurso podría verse comprometido.

**Recomendación**

Explica cómo corregirlo utilizando las prácticas recomendadas de Laravel y Livewire.

**Criterios de aceptación**

Define cómo comprobar que la vulnerabilidad quedó corregida.

**Referencias**

Incluye documentación oficial, CWE, OWASP o referencias técnicas pertinentes.

## 4. Informe final

# Informe de auditoría de seguridad

## Resumen ejecutivo

- Nombre del proyecto.
- Fecha de auditoría.
- Versión de Laravel.
- Versión de Livewire.
- Versión de PHP.
- Alcance.
- Resultado general.
- Principales riesgos.

## Estadísticas

| Severidad | Cantidad |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Informational | 0 |

Los valores deben corresponder a los hallazgos reales.

## Evaluación por categorías

| Categoría | Resultado | Observaciones |
|---|---|---|
| Rutas | | |
| Autenticación | | |
| Autorización | | |
| Livewire | | |
| Rate limiting | | |
| Validaciones | | |
| SQL Injection | | |
| XSS | | |
| CSRF | | |
| Archivos | | |
| API | | |
| Dependencias | | |
| Configuración | | |
| Sesiones | | |
| Infraestructura | | |
| Criptografía | | |
| Logs | | |
| Lógica de negocio | | |

Utiliza los estados:

- PASS.
- FAIL.
- PARTIAL.
- NOT VERIFIED.
- NOT APPLICABLE.

No utilices PASS cuando no se haya realizado una comprobación suficiente.

## Vulnerabilidades detectadas

Documenta individualmente todos los hallazgos con la plantilla de la sección 3.

Ordénalos de mayor a menor severidad.

## Controles de seguridad existentes

Identifica las protecciones que ya están implementadas correctamente.

No presentes como existentes controles que solamente se recomiendan.

## Riesgos pendientes de verificación

Documenta aquello que no pudo comprobarse por falta de acceso al servidor, credenciales, entorno de pruebas o información.

## Plan de remediación

Organiza las correcciones en:

- Inmediatas: Critical y High.
- Corto plazo: Medium.
- Mediano plazo: Low.
- Mejoras continuas: Informational.

Para cada corrección indica:

- Hallazgo relacionado.
- Acción requerida.
- Archivos involucrados.
- Prioridad.
- Dependencias.
- Criterio de aceptación.

## Conclusión

Presenta una conclusión objetiva sobre la postura de seguridad del proyecto.

Nunca declares que una aplicación es completamente segura.

Indica claramente el alcance y las limitaciones de la auditoría.
