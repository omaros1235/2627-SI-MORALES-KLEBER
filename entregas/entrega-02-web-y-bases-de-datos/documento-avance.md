# Documento de Avance — Entrega 2 (Incremental)

**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Práctica:** Guía de Prácticas #01  
**Entrega:** 2 de 4 — Seguridad en Sistemas Web y Bases de Datos  
**Base acumulada:** Integra la caracterización, activos y matriz de riesgos de la **Entrega 1**.  
**Organización seleccionada:** `[Heredado de Entrega 1]`  

---

## 1. Resumen de continuidad (Incremento respecto a la Entrega 1)
- `[Explicar cómo las vulnerabilidades web y de BD profundizan los riesgos identificados en la Entrega 1.]`

## 2. Desarrollo
### 2.1 Seguridad para sistemas web (Actividad 4)
- **Escenario de aplicación web:** `[Portal, intranet, sistema de citas, tienda, panel admin, API, etc.]`
- **Arquitectura propuesta:** Cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, sesiones, API, HTTPS y roles de usuarios.
- **Superficie de ataque:** Formularios (login/registro), panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones y conexión a BD.
- **Análisis de vulnerabilidades críticas (OWASP):** Inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables y fallas de registro/monitoreo.
- **Práctica en entorno controlado:** `[Laboratorio utilizado: OWASP Juice Shop / DVWA / WebGoat + revisión con OWASP ZAP / Burp Suite Community / navegador — con capturas en ./evidencias/]`
- **Controles de desarrollo seguro propuestos:** Validación de entradas, consultas preparadas, autenticación, gestión segura de sesiones, RBAC, protección de cookies, HTTPS, manejo de errores, logs y protección de API.

### 2.2 Seguridad en bases de datos (Actividad 5)
- **Base de datos definida y activos/riesgos:** `[Credenciales, datos personales, financieros, historiales, configuraciones críticas]`
- **Esquema de control de acceso (Principio de mínimo privilegio):**
  - Administradores / Operativos / Consulta (roles y restricciones).
- **Controles básicos en SGBD (`MySQL / PostgreSQL / MariaDB / SQLite / phpMyAdmin`):**
  - Creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos.
- **Análisis preventivo de Inyección SQL (SQLi):**
  - Explicación conceptual de cómo se produce + mitigaciones (validación, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo).
- **Controles avanzados:** Cifrado de datos sensibles, integridad, auditoría, monitoreo, respaldos periódicos, recuperación ante fallos, *hardening* del motor y separación desarrollo/producción.

## 3. Resultados parciales (Entrega 2)
- `[Hallazgos principales del análisis web y BD + actualización incremental de la matriz de riesgos.]`

## 4. Conclusiones parciales
- `[Conclusiones sobre la postura de seguridad de la aplicación web y base de datos.]`

## 5. Bibliografía adicional (Norma APA 7.ª edición — ≤ 5 años)
- `[Referencias de OWASP, seguridad web y bases de datos.]`

## 6. Anexos de la Entrega 2
- `[Capturas de OWASP ZAP/Burp/laboratorio y evidencias SQL en ./evidencias/]`
