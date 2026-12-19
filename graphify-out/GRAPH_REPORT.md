# Graph Report - 2627-SI-Merino-Alexis  (2026-12-18)

## Corpus Check
- Corpus is ~4,804 words - fits in a single context window. You may not need a graph.

## Summary
- 38 nodes · 48 edges · 6 communities
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Seguridad Web y Bases de Datos
- Redes LAN/Wi-Fi y Propuesta Integral
- Guía UEA, Formato y Entrega Final
- Fundamentos, Activos y Gestión de Riesgos
- Modelos y Estándares de Seguridad
- Análisis de Tráfico y Monitoreo

## God Nodes (most connected - your core abstractions)
1. `Entrega 4: Redes LAN/Wi-Fi + propuesta final` - 11 edges
2. `Entrega 1: Fundamentos y riesgos` - 8 edges
3. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 6 edges
4. `Actividad 2: Fundamentos, modelos y estándares` - 5 edges
5. `Entrega 2: Seguridad web` - 5 edges
6. `Entrega 3: Seguridad en bases de datos` - 5 edges
7. `Actividad 1: Entorno organizacional y activos` - 4 edges
8. `Actividad 8: Propuesta integral de seguridad` - 4 edges
9. `Entrega Final en Moodle (Semana 16)` - 3 edges
10. `Actividad 4: Seguridad para sistemas web` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Actividad 8: Propuesta integral de seguridad` --conceptually_related_to--> `Matriz básica de riesgos y tabla de controles`  [INFERRED]
  README.md → entregas/entrega-01-fundamentos-y-riesgos/README.md
- `Entrega 1: Fundamentos y riesgos` --references--> `Guía de Prácticas #01 (UEA-L-UFPTI-015)`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → README.md
- `Entrega 4: Redes LAN/Wi-Fi + propuesta final` --references--> `Entrega Final en Moodle (Semana 16)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → README.md
- `Entrega 1: Fundamentos y riesgos` --references--> `Actividad 2: Fundamentos, modelos y estándares`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → README.md
- `Entrega 1: Fundamentos y riesgos` --references--> `Actividad 3: Gestión de riesgos y amenazas`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → README.md

## Hyperedges (group relationships)
- **Cadena incremental de 4 entregas** — entregas_entrega_01_fundamentos_y_riesgos_readme_entrega_1, entregas_entrega_02_seguridad_web_readme_entrega_2, entregas_entrega_03_seguridad_bases_de_datos_readme_entrega_3, entregas_entrega_04_redes_y_propuesta_final_readme_entrega_4 [EXTRACTED 1.00]
- **Estándares y principios rectores de seguridad** — readme_principios_cid, readme_iso_27001, readme_iso_27002, readme_nist_csf [EXTRACTED 1.00]
- **Herramientas técnicas de práctica y monitoreo** — readme_owasp_herramientas, readme_labs_web, readme_sgbd_herramientas, readme_herramientas_redes, readme_wireshark, readme_wazuh_logs [EXTRACTED 1.00]

## Communities (6 total, 0 thin omitted)

### Community 0 - "Seguridad Web y Bases de Datos"
Cohesion: 0.25
Nodes (9): Entrega 2: Seguridad web, Vulnerabilidades OWASP y controles de desarrollo seguro, Entrega 3: Seguridad en bases de datos, Prevención de inyección SQL y mínimo privilegio, Actividad 4: Seguridad para sistemas web, Actividad 5: Seguridad en bases de datos, Laboratorios web (Juice Shop / DVWA / WebGoat), Revisión web OWASP (ZAP / Burp Suite / DevTools) (+1 more)

### Community 1 - "Redes LAN/Wi-Fi y Propuesta Integral"
Cohesion: 0.29
Nodes (8): Entrega 4: Redes LAN/Wi-Fi + propuesta final, Respaldo, recuperación y respuesta ante incidentes, Segmentación VLAN/ACL y cifrado WPA2/WPA3, Protocolos analizados (ARP/ICMP/DNS/HTTP/HTTPS/DHCP), Actividad 6: Seguridad en redes LAN e inalámbricas, Actividad 8: Propuesta integral de seguridad, Simulación de redes (Packet Tracer / GNS3 / EVE-NG), Principios CID, Trazabilidad y Continuidad

### Community 2 - "Guía UEA, Formato y Entrega Final"
Cohesion: 0.29
Nodes (7): Actividad 9: Presentación final y video (10–15 min), Carpeta guia/ (PDF original), Formato UEA y Norma APA 7ma. Edición, Guía de Prácticas #01 (UEA-L-UFPTI-015), Hoja de ruta (Semanas 1–16), Entrega Final en Moodle (Semana 16), UEA — Seguridad Informática (UEA-L-UFPTI-015)

### Community 3 - "Fundamentos, Activos y Gestión de Riesgos"
Cohesion: 0.33
Nodes (5): Entrega 1: Fundamentos y riesgos, Matriz básica de riesgos y tabla de controles, Actividad 1: Entorno organizacional y activos, Actividad 3: Gestión de riesgos y amenazas, Diagramación (Draw.io / Lucidchart / Visio / Canva)

### Community 4 - "Modelos y Estándares de Seguridad"
Cohesion: 0.50
Nodes (4): Actividad 2: Fundamentos, modelos y estándares, ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST

### Community 5 - "Análisis de Tráfico y Monitoreo"
Cohesion: 0.67
Nodes (3): Actividad 7: Análisis de tráfico y monitoreo, Monitoreo y logs (Wazuh / SO / Web / BD), Wireshark (análisis de tráfico)

## Knowledge Gaps
- **15 isolated node(s):** `UEA — Seguridad Informática (UEA-L-UFPTI-015)`, `Carpeta guia/ (PDF original)`, `Actividad 3: Gestión de riesgos y amenazas`, `ISO/IEC 27001`, `ISO/IEC 27002` (+10 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 17 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 1: Fundamentos y riesgos` connect `Fundamentos, Activos y Gestión de Riesgos` to `Seguridad Web y Bases de Datos`, `Redes LAN/Wi-Fi y Propuesta Integral`, `Guía UEA, Formato y Entrega Final`, `Modelos y Estándares de Seguridad`?**
  _High betweenness centrality (0.516) - this node is a cross-community bridge._
- **What connects `UEA — Seguridad Informática (UEA-L-UFPTI-015)`, `Carpeta guia/ (PDF original)`, `Actividad 3: Gestión de riesgos y amenazas` to the rest of the system?**
  _15 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 4: Redes LAN/Wi-Fi + propuesta final` connect `Redes LAN/Wi-Fi y Propuesta Integral` to `Seguridad Web y Bases de Datos`, `Guía UEA, Formato y Entrega Final`, `Fundamentos, Activos y Gestión de Riesgos`, `Análisis de Tráfico y Monitoreo`?**
  _High betweenness centrality (0.478) - this node is a cross-community bridge._
- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Guía UEA, Formato y Entrega Final` to `Fundamentos, Activos y Gestión de Riesgos`?**
  _High betweenness centrality (0.205) - this node is a cross-community bridge._