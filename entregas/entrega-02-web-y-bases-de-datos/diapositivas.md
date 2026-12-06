# Diapositivas — Entrega 2: Seguridad Web y Bases de Datos

---

## Diapositiva 1: Portada
- **Título:** Seguridad en Sistemas Web y Bases de Datos — Entrega 2
- **Subtítulo:** Incremento sobre `[Nombre de la empresa]`
- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)

---

## Diapositiva 2: Escenario y Arquitectura de la Aplicación Web
- **Aplicación:** `[Nombre / tipo de sistema web]`
- **Capas:** Cliente → Servidor Web (HTTPS) → Servidor de Aplicaciones / API → Base de Datos
- **Autenticación, sesiones y roles:** `[Resumen del flujo]`

---

## Diapositiva 3: Superficie de Ataque y Vulnerabilidades OWASP
- **Superficie de ataque:** Login, registro, panel admin, parámetros URL, subida de archivos, API, cookies, sesiones, conexión BD.
- **Riesgos OWASP evaluados:** Inyección, autenticación, control de acceso roto, exposición de datos, XSS, configuración insegura, componentes vulnerables y logs.

---

## Diapositiva 4: Revisión en Entorno Controlado (Evidencias)
- **Laboratorio académico:** `[OWASP Juice Shop / DVWA / WebGoat]`
- **Herramienta:** `[OWASP ZAP / Burp Suite Community / Navegador]`
- **Capturas:** `[Insertar capturas de ./evidencias/ y explicar hallazgos]`

---

## Diapositiva 5: Controles de Desarrollo Seguro
- Validación de entradas y consultas preparadas
- Gestión segura de sesiones, cookies y HTTPS
- Control de acceso por roles (RBAC) y protección de API
- Manejo seguro de errores y registro de eventos

---

## Diapositiva 6: Seguridad y Control de Acceso en Base de Datos
- **Datos protegidos:** `[Credenciales, datos personales, transacciones, etc.]`
- **Roles (Mínimo privilegio):** Administrador | Operativo | Consulta
- **Controles en SGBD:** Usuarios, privilegios, contraseñas robustas, copias de seguridad, restauración y auditoría.

---

## Diapositiva 7: Prevención de Inyección SQL y Controles Avanzados
- **Cómo ocurre SQLi:** `[Diagrama o ejemplo conceptual simple]`
- **Mitigación:** Consultas preparadas, validación, procedimientos seguros, mínimo privilegio y monitoreo.
- **Controles avanzados:** Cifrado, *hardening*, separación dev/prod y respaldo periódico.

---

## Diapositiva 8: Actualización de Riesgos y Siguiente Paso
- **Impacto en la matriz de riesgos:** `[Riesgos mitigados tras la Entrega 2]`
- **Próximo incremento (Entrega 3):** Diseño de red LAN y Wi-Fi segura + análisis de tráfico y monitoreo.
