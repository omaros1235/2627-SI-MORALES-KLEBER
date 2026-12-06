# Etapa 3: Seguridad en Redes LAN e Inalámbricas, Tráfico y Monitoreo

- **Periodo sugerido:** Semanas 9 a 12.
- **Cobertura de la guía:** Actividades **6 y 7** (incremento sobre las Etapas 1 y 2).
- **Estado:** Se ejecutará después de completar la Etapa 2.

## Qué haremos en esta etapa
1. **Seguridad en redes LAN e inalámbricas (Actividad 6):**
   - Diseñar o simular la red LAN básica de la organización (Cisco Packet Tracer / GNS3 / EVE-NG / Draw.io) con router, switch, equipos finales, servidor, punto de acceso Wi-Fi, VLAN, firewall/filtrado e internet simulado.
   - Identificar amenazas LAN y proponer/aplicar controles (segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, *port security*, monitoreo y *hardening*).
   - Diseñar una red inalámbrica segura (**WPA2/WPA3**, red de invitados separada, ubicación de AP, firmware actualizado, sin WPS) y compararla con configuraciones inseguras.
2. **Análisis de tráfico, monitoreo y evidencias técnicas (Actividad 7):**
   - Capturar y analizar tráfico en entorno propio o simulado (**Wireshark**, simulador o logs): ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP y autenticación.
   - Interpretar dirección origen/destino, protocolo, tipo de paquete, puerto, riesgo asociado y recomendación.
   - Complementar con revisión de logs o monitoreo (**Wazuh**, logs de SO, web o BD) cuando esté disponible.

## Entregables a generar en esta carpeta
- `documento-avance.md` — Documento de avance incremental (formato UEA).
- `guion-video.md` — Guion para el video de presentación de la Etapa 3.
- `diapositivas.md` — Diapositivas de apoyo para exponer la etapa.
- [`evidencias/`](./evidencias) — Archivos/capturas de topología de red, capturas de Wireshark y registros/logs.
