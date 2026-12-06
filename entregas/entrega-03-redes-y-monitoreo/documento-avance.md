# Documento de Avance — Entrega 3 (Incremental)

**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Práctica:** Guía de Prácticas #01  
**Entrega:** 3 de 4 — Seguridad en Redes LAN e Inalámbricas, Análisis de Tráfico y Monitoreo  
**Base acumulada:** Integra la topología organizacional (Entrega 1) y los servicios web/BD (Entrega 2).  
**Organización seleccionada:** `[Heredado de Entrega 1]`  

---

## 1. Resumen de continuidad (Incremento respecto a las Entregas 1 y 2)
- `[Explicar cómo la segmentación de red, protección Wi-Fi y monitoreo protegen los servidores web, bases de datos y usuarios definidos previamente.]`

## 2. Desarrollo
### 2.1 Seguridad en redes LAN e inalámbricas (Actividad 6)
- **Simulación / diseño de topología LAN (`Cisco Packet Tracer / GNS3 / EVE-NG / Draw.io`):**
  - Componentes: Router, Switch, Equipos finales, Servidor, Punto de acceso inalámbrico, Segmentos/VLAN, Firewall o reglas de filtrado, conexión a internet simulada.
- **Amenazas y problemáticas LAN:** Acceso no autorizado, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, configuraciones por defecto, propagación de malware.
- **Controles LAN aplicados o propuestos:** Segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo, logs y *hardening*.
- **Diseño de red inalámbrica segura:** SSID, autenticación, cifrado **WPA2 o WPA3**, contraseña robusta, red de invitados aislada, ubicación de AP, control de cobertura, firmware actualizado y desactivación de funciones inseguras.
- **Cuadro comparativo (Wi-Fi insegura vs. Wi-Fi segura):**

| Aspecto | Configuración Insegura | Riesgo Asociado | Configuración Segura Propuesta |
| :--- | :--- | :--- | :--- |
| Cifrado | Red abierta / WEP | `[Interceptación]` | WPA2-AES / WPA3 |
| Segmentación | Misma red interna e invitados | `[Acceso lateral]` | VLAN separada para invitados |
| WPS / Credenciales | WPS activo / clave compartida | `[Fuerza bruta]` | WPS desactivado / clave robusta |

### 2.2 Análisis de tráfico, monitoreo y evidencias técnicas (Actividad 7)
- **Herramienta utilizada (`Wireshark / Simulador / Wazuh / Logs`):** `[Detallar entorno controlado]`
- **Tabla de interpretación de tráfico capturado (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP):**

| Protocolo | IP Origen | IP Destino | Puerto | Tipo de paquete | Posible riesgo | Recomendación de seguridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[Ej. HTTP]` | `[IP]` | `[IP]` | `80` | `[Texto claro]` | `[Exposición de datos]` | `[Migrar a HTTPS/TLS]` |

- **Monitoreo y revisión de logs (`Wazuh / SO / Web / BD`):** `[Hallazgos de registros revisados]`
- **Evidencias técnicas:** `[Referencias a capturas en ./evidencias/]`

## 3. Resultados parciales (Entrega 3)
- `[Resumir la mejora de postura en red LAN/Wi-Fi y los hallazgos reales en las capturas de tráfico.]`

## 4. Conclusiones parciales
- `[Conclusiones sobre segmentación, cifrado inalámbrico y visibilidad mediante monitoreo.]`

## 5. Bibliografía adicional (Norma APA 7.ª edición — ≤ 5 años)
- `[Referencias sobre seguridad en redes LAN, Wi-Fi y monitoreo.]`

## 6. Anexos de la Entrega 3
- `[Archivos de simulación, capturas de topología, Wireshark y logs en ./evidencias/]`
