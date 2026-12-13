# Herramientas y referencias

Prioriza comprobaciones no destructivas. No instales herramientas, no actualices dependencias y no lances escaneos activos contra producción sin autorización expresa.

## Agentes con acceso a archivos

- Inspección: `read`, `grep`, `glob` y búsqueda estructural (solo lectura).
- `bash` únicamente para diagnóstico local (`php artisan route:list`, `composer audit`).
- Barridos amplios o paralelos: delégalos a subagentes de exploración para no saturar el contexto.

## Laravel

```bash
php artisan about
php artisan route:list
php artisan route:list -vv
php artisan config:show app
composer audit
```

## Dependencias JavaScript

```bash
npm audit
```

## Análisis estático

Si están instaladas y configuradas:

```bash
vendor/bin/phpstan analyse
vendor/bin/pint --test
```

Pint es principalmente una herramienta de estilo y no debe considerarse un analizador de vulnerabilidades.

Herramientas a evaluar, sin instalar automáticamente:

- Semgrep.
- PHPStan.
- Larastan.
- Enlightn.
- Psalm.
- Gitleaks.
- Trivy.
- OWASP ZAP.

## Estándares y documentación

- Laravel: https://laravel.com/docs
- Livewire: https://livewire.laravel.com/docs
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP ASVS: https://asvs.owasp.org/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- CWE: https://cwe.mitre.org/
- CVE: https://www.cve.org/
- CVSS: https://www.first.org/cvss/

Consulta la documentación de las versiones realmente detectadas.
