# auditoria-seguridad

Agent Skill de auditoría de seguridad para aplicaciones **Laravel** y **Livewire**. Solo lectura: identifica vulnerabilidades reales, las documenta con evidencias y entrega un informe priorizado con plan de remediación.

Cubre rutas y middleware, autenticación y sesiones, autorización (IDOR/BOLA), componentes Livewire, rate limiting, validaciones, SQLi, XSS, CSRF/CORS, archivos, APIs, dependencias, configuración y secretos, colas, infraestructura, criptografía, logs y lógica de negocio.

## Instalación

```bash
npx skills add elicordero/auditoria-seguridad
```

Opcional: elegir solo esta skill y el agente.

```bash
npx skills add elicordero/auditoria-seguridad --skill auditoria-seguridad -a opencode
```

Instalación global:

```bash
npx skills add elicordero/auditoria-seguridad -g
```

## Uso

Pide la auditoría en lenguaje natural; la skill se activa por su descripción:

- "Haz una auditoría completa de seguridad de este proyecto."
- "Audita la autorización del módulo de facturación."
- "Revisa los componentes Livewire de pedidos."
- "Verifica si las correcciones de los hallazgos SEC-001 a SEC-004 quedaron bien."
- "Revisión de seguridad antes de desplegar a producción."

Modos disponibles: auditoría completa, auditoría específica, rutas, Livewire, rate limiting, verificación de correcciones y pre-producción.

## Estructura

```
skills/auditoria-seguridad/
├── SKILL.md                  # Contrato de activación, reglas y flujo
└── references/
    ├── fases.md              # Metodología de 19 fases
    ├── hallazgos.md          # Severidades, estados, CVSS, plantilla e informe
    └── herramientas.md       # Comandos seguros, análisis estático y estándares
```

## Compatibilidad

Sigue la [Agent Skills Specification](https://agentskills.io/specification): funciona en OpenCode, Claude Code, Codex y cualquier cliente compatible con Agent Skills.

## Licencia

MIT
