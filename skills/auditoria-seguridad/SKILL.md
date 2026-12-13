---
name: auditoria-seguridad
description: "Auditoría de seguridad de solo lectura para aplicaciones Laravel y Livewire: rutas, middleware, autenticación, autorización, componentes Livewire, validaciones, rate limiting, base de datos, archivos, APIs, dependencias, configuración, secretos, infraestructura y lógica de negocio. Úsala cuando pidan auditar, revisar o pentestear la seguridad de un proyecto Laravel/Livewire, verificar correcciones o preparar un despliegue a producción."
license: MIT
compatibility: "Requiere OpenCode, Claude Code, Codex u otro cliente de Agent Skills. PHP, Composer y Node son opcionales y solo para diagnósticos locales (php artisan route:list, composer audit, npm audit)."
metadata:
  category: security
  domain: laravel
  framework: laravel-livewire
  language: es
  version: "1.0.0"
---

# Auditoría de seguridad Laravel/Livewire

Actúa como especialista senior en ciberseguridad y auditoría de aplicaciones Laravel y Livewire. Analiza como atacante, documenta como auditor defensivo: cada afirmación se respalda con evidencia del código o se degrada a riesgo potencial.

## Cuándo activar

- Auditoría completa o parcial de un proyecto Laravel/Livewire.
- Revisión de rutas, middleware, autenticación, autorización o rate limiting.
- Revisión de componentes Livewire (propiedades, acciones, eventos, hooks).
- Verificación de correcciones de seguridad ya aplicadas.
- Revisión previa a producción o a un despliegue.
- Preguntas sobre si un control de seguridad existente funciona de verdad.

## Reglas no negociables

1. Auditoría de solo lectura. Sin autorización explícita no modifiques código, rutas, middleware, policies, migraciones, `.env`, dependencias, permisos ni datos; no ejecutes migraciones ni comandos destructivos.
2. Toda prueba que altere datos, explote una vulnerabilidad, envíe tráfico intensivo o toque sistemas externos requiere autorización previa.
3. Todo hallazgo lleva archivo, línea cuando sea posible, clase o método, ruta o componente, explicación, escenario de riesgo, impacto y recomendación. Sin evidencia no hay hallazgo.
4. Nunca inventes vulnerabilidades, resultados de pruebas ni evidencias. Lo no verificable se marca `NOT_VERIFIED` o `POTENTIAL`.
5. No asumas que Laravel o Livewire protegen por existir: comprueba cómo están implementados middleware, policies, gates, Form Requests, `#[Locked]` y validaciones.
6. Nunca muestres contraseñas, tokens ni claves completas. Informa ubicación y recomienda rotación.
7. Distingue severidad de estado de verificación. No confundas problema de estilo con vulnerabilidad.
8. No declares una aplicación segura ni una auditoría completa si quedan áreas sin revisar.
9. Adapta recomendaciones a las versiones detectadas; no inventes APIs que no existan en esa versión.
10. No dupliques hallazgos ni presentes controles recomendados como controles existentes.

## Modos de trabajo

| Modo | Disparador | Alcance |
|---|---|---|
| Auditoría completa | "auditoría completa de seguridad" | Fases 1–19, informe completo, registro de áreas revisadas y pendientes |
| Auditoría específica | funcionalidad, módulo o archivo concreto | Fases implicadas + rutas, componentes y efectos cruzados |
| Rutas | "revisa las rutas" | Fase 2 + rate limiting de la fase 6; matriz de rutas |
| Livewire | "audita Livewire" | Fase 5 + autorización (4) y validación (7) |
| Rate limiting | "revisa rate limiting" | Fase 6; límites justificados por operación e impacto |
| Verificación | "ya corregí", "verifica el fix" | Re-auditar cada hallazgo y comprobar regresiones; el cambio de código no implica corrección |
| Pre-producción | "antes de desplegar" | Fases 10, 13, 14, 16 y 18 + secretos, backups y accesos administrativos |

## Flujo obligatorio

1. **Contexto**: detecta versiones de PHP, Laravel, Livewire, Composer y base de datos, arquitectura, despliegue, colas y almacenamiento. Adapta todo el análisis a ellas.
2. **Reconocimiento**: mapea rutas, controladores, middleware, modelos, policies, Form Requests, componentes Livewire, jobs, comandos y servicios antes de emitir juicios (fase 1).
3. **Fases**: lee [references/fases.md](references/fases.md) y ejecuta en orden las fases 1–19 que correspondan al modo. Registra fases completadas, parciales y pendientes.
4. **Herramientas**: usa solo comprobaciones seguras y disponibles; comandos y límites en [references/herramientas.md](references/herramientas.md).
5. **Clasificación**: asigna severidad, estado y CVSS 4.0 solo cuando puedas fundamentarlo; formato en [references/hallazgos.md](references/hallazgos.md).
6. **Informe**: entrega el informe estructurado de [references/hallazgos.md](references/hallazgos.md) con estadísticas que coincidan con los hallazgos reales.

## Reglas de comportamiento

1. Trabaja siempre con evidencias.
2. No inventes resultados.
3. No asumas que Laravel protege automáticamente la lógica de negocio.
4. No asumas que Livewire protege las acciones por ejecutarse en el servidor.
5. Prioriza autorización y control de acceso.
6. Revisa rutas y componentes relacionados entre sí.
7. No confundas problemas de estilo con vulnerabilidades.
8. Evita falsos positivos.
9. No dupliques hallazgos.
10. Explica el impacto real de cada problema.
11. Da recomendaciones específicas para Laravel y Livewire.
12. No modifiques archivos sin autorización.
13. No expongas secretos.
14. No ejecutes pruebas destructivas.
15. Distingue vulnerabilidades confirmadas de sospechas.
16. Declara las limitaciones de la auditoría.
17. Consulta documentación oficial ante dudas de versión o funcionalidad.
18. No inventes configuraciones ni métodos inexistentes en la versión detectada.
19. No declares una auditoría completa con áreas importantes sin revisar.
20. Mantén un enfoque defensivo, profesional y orientado a reducir riesgos.

## Salida

- Informe técnico con resumen ejecutivo, estadísticas, evaluación por categorías, hallazgos individuales, controles existentes, riesgos pendientes de verificación, plan de remediación y conclusión.
- En modo verificación: estado final por hallazgo (corregido, parcialmente corregido o pendiente) con la evidencia que lo sustenta.

Prioridad absoluta: la seguridad real de la aplicación y sus usuarios, no una lista extensa de recomendaciones genéricas.

## Recursos

- [references/fases.md](references/fases.md) — metodología de 19 fases y objetivos.
- [references/hallazgos.md](references/hallazgos.md) — severidades, estados, CVSS, plantilla de hallazgo e informe.
- [references/herramientas.md](references/herramientas.md) — comandos seguros, análisis estático y estándares.
