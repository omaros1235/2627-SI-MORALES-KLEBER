# Etapa 2: Seguridad en Sistemas Web y Bases de Datos

- **Periodo sugerido:** Semanas 5 a 8.
- **Cobertura de la guía:** Actividades **4 y 5** (incremento sobre la Etapa 1).
- **Estado:** Se ejecutará después de completar la Etapa 1.

## Qué haremos en esta etapa
1. **Seguridad para sistemas web (Actividad 4):**
   - Definir la aplicación web de la organización y describir su arquitectura (cliente, servidor web, servidor de aplicaciones, API, BD, HTTPS, sesiones y roles).
   - Identificar la superficie de ataque y analizar vulnerabilidades críticas según **OWASP**.
   - Realizar una revisión básica en un **entorno controlado** (OWASP Juice Shop / DVWA / WebGoat + OWASP ZAP / Burp Suite Community / navegador) sin intervenir sistemas reales.
   - Proponer controles de desarrollo seguro (validación, consultas preparadas, sesiones, cookies, RBAC, HTTPS, logs y API).
2. **Seguridad en bases de datos (Actividad 5):**
   - Definir la base de datos del escenario y sus activos, amenazas y riesgos.
   - Diseñar el control de acceso bajo el **principio de mínimo privilegio** (administradores, operativos y consulta).
   - Describir o implementar controles básicos en SGBD (MySQL / PostgreSQL / MariaDB / SQLite / phpMyAdmin): usuarios, privilegios, contraseñas, respaldos y auditoría.
   - Analizar de forma preventiva la **inyección SQL (SQLi)** y proponer controles avanzados (cifrado, *hardening*, separación dev/prod, recuperación).
3. **Actualización incremental:** Integrar los hallazgos web y de BD en la matriz de riesgos de la Etapa 1.

## Entregables a generar en esta carpeta
- `documento-avance.md` — Documento de avance incremental (formato UEA).
- `guion-video.md` — Guion para el video de presentación de la Etapa 2.
- `diapositivas.md` — Diapositivas de apoyo para exponer la etapa.
- [`evidencias/`](./evidencias) — Capturas del laboratorio controlado, revisión web y controles/scripts SQL.
