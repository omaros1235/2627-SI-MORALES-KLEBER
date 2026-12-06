# Proyecto: Guía de Prácticas #01 — Seguridad Informática (UEA)

> **Estado del proyecto:** Análisis de la guía completado. **Empresa / organización por definir** (pendiente elegir si será real o ficticia antes de iniciar la ejecución de las actividades).

---

## 1. Datos Generales de la Práctica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad** | Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(integra contenidos de todas las unidades)* |
| **N° de Práctica** | Práctica #01 — Componente Práctico - Experimental |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración estimada** | 32 horas |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Cronograma** | Desarrollo progresivo de la **semana 1 a la 15**; entrega final al concluir la **semana 16** en el Aula Virtual (Moodle) |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |

---

## 2. Objetivo y Alcance Ético

- **Objetivo:** Integrar los fundamentos de la seguridad informática aplicando análisis de activos, riesgos, controles físicos y lógicos, seguridad en sistemas web, seguridad en bases de datos y diseño de redes LAN e inalámbricas seguras mediante herramientas digitales, simuladores y laboratorios virtuales.
- **Regla ética y legal obligatoria:** Todas las pruebas, revisiones, escaneos o simulaciones deben realizarse **exclusivamente en entornos controlados, académicos, propios o expresamente autorizados**. Queda prohibida cualquier intervención sobre sistemas reales sin autorización.

---

## 3. Estado Actual y Decisiones Pendientes

- [x] Repositorio Git inicializado y clonado.
- [x] Carpeta [`guia/`](./guia) creada para almacenar el documento PDF original.
- [x] Análisis detallado de requisitos, actividades y entregables de la guía.
- [x] Estructura de **4 entregas parciales e incrementales** creada (con plantillas de documento de avance, guion de video y diapositivas en cada entrega).
- [ ] **Definir la organización/empresa de estudio** (real o ficticia: institución educativa, empresa comercial, clínica, cooperativa, entidad pública, pequeña empresa tecnológica, etc.).
- [ ] Definir si el trabajo se realizará de forma individual o en equipo (máximo 3 integrantes).
- [ ] Seleccionar el conjunto de herramientas y simuladores que se instalarán/usarán en el entorno controlado.

---

## 4. Estructura del Proyecto y Entregables Finales (Semana 16)

El proyecto culmina con dos entregables principales en el Aula Virtual (Moodle):

1. **Informe Final de la Práctica (Formato oficial UEA)** con los siguientes apartados obligatorios:
   - **Introducción:** Fundamentación teórica, antecedentes y justificación con citas bibliográficas (máximo 5 años de antigüedad).
   - **Desarrollo:** Actividades ejecutadas, descripción de escenarios (escritorio, espacios abiertos, instalaciones), ubicación y procedimientos paso a paso.
   - **Resultados:** Hallazgos obtenidos en relación directa con cada actividad de la guía.
   - **Conclusiones:** Síntesis precisa, concisa y clara vinculada al objetivo de la práctica.
   - **Bibliografía:** Formato **Norma APA 7.ª edición** (fuentes con máximo 5 años de antigüedad, salvo excepciones justificadas).
   - **Anexos:** Diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores/herramientas y enlace al video.
2. **Video o exposición virtual (10 a 15 minutos)** con permisos de acceso habilitados, presentando el escenario, activos, matriz de riesgos, análisis web, análisis de base de datos, diseño/simulación LAN e inalámbrica, evidencias, propuesta integral y conclusiones.

---

## 5. Análisis Detallado de las 9 Fases a Desarrollar

### Fase 1: Caracterización del entorno organizacional y activos de información
- **1.1 – 1.2:** Seleccionar la organización (real o ficticia) y documentar su contexto: nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información, conectividad interna/externa y necesidades de protección.
- **1.3 – 1.4:** Identificar y clasificar activos (equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN/Wi-Fi, móviles y nube si aplica) bajo criterios **CIA** (Confidencialidad, Integridad y Disponibilidad).
- **1.5:** Elaborar el **diagrama general del entorno tecnológico** (usuarios, áreas, LAN, Wi-Fi, servidores, base de datos, aplicación web, salida a internet y controles de seguridad actuales o propuestos).

### Fase 2: Fundamentos, modelos y estándares de seguridad informática
- **2.1:** Aplicar al caso los principios: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2:** Vincular el escenario con estándares y marcos: **ISO/IEC 27001**, **ISO/IEC 27002**, **NIST Cybersecurity Framework**, gestión de riesgos y políticas internas.
- **2.3:** Definir medidas de seguridad física y lógica (acceso físico, respaldo, antivirus/EDR, parches, contraseñas, políticas de usuarios, registro de eventos, segmentación y cifrado).
- **2.4:** Construir una **tabla relacional**: `Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado`.

### Fase 3: Gestión del riesgo, amenazas y vulnerabilidades
- **3.1:** Identificar amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de datos, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web/BD, interceptación Wi-Fi).
- **3.2:** Caracterizar perfiles de atacantes (interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal, actor oportunista).
- **3.3 – 3.4:** Elaborar una **matriz básica de riesgos** (`Activo | Amenaza | Vulnerabilidad | Probabilidad | Impacto | Nivel de riesgo | Tratamiento`) y priorizarlos (atención inmediata vs. controles preventivos, correctivos o de monitoreo).

### Fase 4: Seguridad para sistemas web
- **4.1 – 4.2:** Definir una aplicación web acorde a la organización (portal, tienda, citas, intranet, panel admin, API, etc.) y describir su arquitectura (cliente, servidor web, servidor de apps, BD, autenticación, sesiones, API, HTTPS y roles).
- **4.3 – 4.4:** Identificar la superficie de ataque (login, registro, panel admin, parámetros URL, subida de archivos, API, cookies, sesiones, conexión a BD) y analizar vulnerabilidades **OWASP** (inyección, autenticación, control de acceso roto, exposición de datos, configuración insegura, XSS, componentes vulnerables, fallas de registro/monitoreo).
- **4.5 – 4.6:** Usar un laboratorio controlado (**OWASP Juice Shop, DVWA, WebGoat** u otro) y ejecutar revisión básica con **OWASP ZAP, Burp Suite Community**, herramientas del navegador o listas de verificación manuales, documentando capturas y hallazgos generales.
- **4.7:** Proponer controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, gestión de sesiones, RBAC, protección de cookies, HTTPS, manejo de errores, logs y protección de API).

### Fase 5: Seguridad en bases de datos
- **5.1 – 5.2:** Definir una base de datos del escenario y mapear activos, amenazas y riesgos (información sensible, credenciales, datos personales, financieros, académicos, transacciones y configuraciones).
- **5.3 – 5.4:** Diseñar esquema de control de acceso (administradores, operativos, consulta, mínimo privilegio) y describir o implementar controles básicos en **MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin** (usuarios, privilegios, revocación, contraseñas, backups, restauración y auditoría).
- **5.5:** Analizar preventivamente la **inyección SQL** (cómo ocurre y cómo mitigarla con validación, consultas preparadas, procedimientos almacenados seguros, control de errores, mínimo privilegio y monitoreo).
- **5.6:** Proponer controles avanzados (cifrado, integridad, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, *hardening* y separación de entornos desarrollo/producción).

### Fase 6: Seguridad en redes LAN e inalámbricas
- **6.1 – 6.2:** Diseñar o simular una red LAN básica (router, switch, hosts, servidor, punto de acceso inalámbrico, segmentos, VLAN si aplica, firewall/reglas e internet simulado).
- **6.3 – 6.4:** Identificar amenazas LAN y proponer/aplicar controles (VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, *port security*, monitoreo, logs y *hardening*).
- **6.5 – 6.6:** Diseñar una red inalámbrica segura (SSID, autenticación, **WPA2/WPA3**, contraseña robusta, red de invitados aislada, ubicación de AP, control de cobertura, firmware actualizado) y compararla frente a configuraciones inseguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS activo, sin segmentación).

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1 – 7.3:** Capturar y analizar tráfico en entorno controlado/simulado (**Wireshark**, simulador o logs): ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación o pruebas internas; interpretando origen, destino, protocolo, tipo de paquete, puerto, riesgo y recomendación.
- **7.4 – 7.5:** Complementar cuando sea posible con monitoreo/logs (**Wazuh**, logs de SO, servidor web o BD) y adjuntar capturas claras con su explicación técnica.

### Fase 8: Propuesta integral de seguridad informática
- **8.1 – 8.2:** Consolidar todos los resultados en una propuesta completa que integre: escenario, inventario de activos, matriz de riesgos, controles (físicos, lógicos, web, BD, LAN, Wi-Fi), políticas básicas, monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes.
- **8.3 – 8.4:** Crear el **diagrama final de la solución de seguridad** y justificar su aporte a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad del negocio.

### Fase 9: Presentación final del proyecto
- **9.1 – 9.3:** Redactar el informe en formato UEA, grabar el video/exposición de **10 a 15 minutos** e integrar todos los anexos y evidencias técnicas.

---

## 6. Herramientas Sugeridas por Categoría

| Categoría | Herramientas mencionadas en la guía |
| :--- | :--- |
| **Diagramación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Laboratorios y revisión web** | OWASP Juice Shop, DVWA, WebGoat, OWASP ZAP, Burp Suite Community |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Tráfico, auditoría y logs** | Wireshark, Wazuh, Kali Linux *(solo en entornos controlados)* |

---

## 7. Plan de 4 Entregas Parciales e Incrementales

El proyecto se organiza en **4 entregas progresivas** que cubren las 9 actividades de la guía. Cada entrega construye sobre la anterior e incluye su **documento de avance**, **guion de video**, **diapositivas** y carpeta de **evidencias**:

| Entrega | Periodo sugerido | Fases de la guía | Carpeta y recursos |
| :--- | :--- | :--- | :--- |
| **Entrega 1** | Semanas 1 – 4 | **Fases 1, 2 y 3:** Entorno organizacional, activos CIA, estándares (ISO/NIST) y matriz de riesgos | [`entregas/entrega-01-entorno-y-riesgos/`](./entregas/entrega-01-entorno-y-riesgos) |
| **Entrega 2** | Semanas 5 – 8 | **Fases 4 y 5:** Seguridad en sistemas web (OWASP) y seguridad en bases de datos (SQLi, RBAC) | [`entregas/entrega-02-web-y-bases-de-datos/`](./entregas/entrega-02-web-y-bases-de-datos) |
| **Entrega 3** | Semanas 9 – 12 | **Fases 6 y 7:** Diseño LAN e inalámbrico (VLAN, ACL, WPA2/WPA3), Wireshark y logs | [`entregas/entrega-03-redes-y-monitoreo/`](./entregas/entrega-03-redes-y-monitoreo) |
| **Entrega 4 (Final)** | Semanas 13 – 16 | **Fases 8 y 9:** Propuesta integral, informe oficial UEA (APA 7) y video final (10–15 min) | [`entregas/entrega-04-propuesta-final/`](./entregas/entrega-04-propuesta-final) |

## 8. Estructura Actual del Repositorio

```text
2627-SI-MORALES-KLEBER/
├── README.md
├── guia/
│   └── README.md
└── entregas/
    ├── entrega-01-entorno-y-riesgos/
    │   ├── README.md
    │   ├── documento-avance.md
    │   ├── guion-video.md
    │   ├── diapositivas.md
    │   └── evidencias/
    ├── entrega-02-web-y-bases-de-datos/
    │   ├── README.md
    │   ├── documento-avance.md
    │   ├── guion-video.md
    │   ├── diapositivas.md
    │   └── evidencias/
    ├── entrega-03-redes-y-monitoreo/
    │   ├── README.md
    │   ├── documento-avance.md
    │   ├── guion-video.md
    │   ├── diapositivas.md
    │   └── evidencias/
    └── entrega-04-propuesta-final/
        ├── README.md
        ├── documento-avance.md
        ├── guion-video.md
        ├── diapositivas.md
        └── evidencias/
```

> *Nota: Cuando definas la empresa/organización (real o ficticia), comenzaremos por completar la **Entrega 1** (documento de avance, guion y diapositivas con datos reales del caso).*
