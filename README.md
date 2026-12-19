# 2627-SI-Merino-Alexis — Guía de Prácticas #01 (Seguridad Informática)

Repositorio para la planificación, documentación, evidencias y entregables de la **Guía de Prácticas #01** de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`) de la **Universidad Estatal Amazónica (UEA)**.

> **Estado del proyecto:** 🟢 **Entrega 01 completada (borrador documental listo para revisión)**
>
> - **Organización / caso de estudio:** ✅ **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)** *(anonimizado a partir de información pública de la UEA; equipo TIC supuesto de **10 especialistas** 🟣; sin contraseñas, datos personales, RUC, nombres de funcionarios ni diagramas internos reales)*. Trazabilidad de fuentes en [`entregas/entrega-01-fundamentos-y-riesgos/evidencias/contexto-base-uea.md`](./entregas/entrega-01-fundamentos-y-riesgos/evidencias/contexto-base-uea.md).
> - **Convención de etiquetas de datos:** 🟢 público verificado · 🟣 generado · 🟢🟣 mixto · ⚪ juicio del analista.
> - **Modalidad de trabajo:** ✅ **Grupal (3 integrantes):**
>   - Alexis Efrain Merino Moya
>   - Lilia Lucely Maya Enriquez
>   - Cristian Paul Calva Abad
> - **Ejecución de actividades:** Entrega 01 (**Actividades 1, 2 y 3**) ✅ lista para revisión · Entregas 02, 03 y 04 (**Actividades 4–9**) ⬜ sin iniciar.
> - **Archivo de la guía:** ✅ Guardado en [`guia/guia-practicas-01-seguridad-informatica.pdf`](./guia/guia-practicas-01-seguridad-informatica.pdf) (pendiente añadir el **Anexo 2** si corresponde).

---

## 1. Ficha técnica de la guía

| Campo | Detalle |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática |
| **Documento** | Guía de Prácticas del Componente Práctico - Experimental |
| **Unidad de Organización Curricular** | Profesional |
| **Campo de estudio** | Profesional |
| **N° Práctica** | 1 |
| **Periodo Académico** | *(Sin especificar en el PDF)* |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Nombre de la Unidad** | Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(integra todas las unidades de la asignatura)* |
| **Ambiente** | *(Sin especificar en el PDF)* |
| **Duración** | 32 horas |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Cronograma** | Desarrollo progresivo: semanas **1 a 15** · Entrega final: finalizar **semana 16** |
| **Canal de entrega** | Aula Virtual (**Moodle**) de la asignatura |
| **Título de la práctica** | *Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.* |

---

## 2. Objetivo y alcance

Desarrollar un esquema integral de seguridad informática aplicado a un entorno organizacional controlado que permita:

1. Describir conceptos, objetivos, modelos, estándares y componentes de la seguridad informática.
2. Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
3. Evaluar amenazas y riesgos en sistemas informáticos y bases de datos.
4. Diseñar soluciones de seguridad para redes de computadores, LAN e inalámbricas.
5. Sustentar todo mediante herramientas digitales, simuladores, laboratorios virtuales y análisis técnico en entornos controlados.

> **Consideración ética y legal:** Todo el trabajo debe realizarse bajo principios éticos, académicos y legales, **evitando cualquier prueba, escaneo, acceso o intervención sobre sistemas reales sin autorización expresa**. Las pruebas técnicas deben limitarse a entornos propios, simulados o laboratorios académicos autorizados.

---

## 3. Análisis de requisitos de entrega y formato

### Modalidad y escenarios
- **Trabajo:** Individual o grupal (máximo **3 personas**).
- **Fuente primaria:** Escenario correspondiente al lugar donde vive el estudiante y/o cercano.
- **Fuente secundaria:** Escenarios de escritorio (virtuales) que fortalezcan la investigación.

### Estructura obligatoria del informe (Formato UEA)
1. **Introducción:** Fundamentación teórica (conceptualizaciones), antecedentes y justificación. **Requiere citas bibliográficas con autores de no más de 5 años de publicación.**
2. **Desarrollo:** Actividades realizadas, escenarios (escritorio, espacios abiertos, instalaciones), ubicación, características relevantes y explicación de los procedimientos.
3. **Resultados:** Resultados obtenidos explicados en función de las actividades de la guía.
4. **Conclusiones:** Hallazgos más relevantes, redacción precisa, concisa y clara a partir del objetivo de la práctica.
5. **Bibliografía:** Referencias en **Norma APA 7ma. Edición** (solo excepcionalmente mayores a 5 años de antigüedad).
6. **Anexos:** Fotografías, capturas de pantalla, diagramas, matrices, tablas, evidencias y enlaces necesarios.

### Entregables finales (Semana 16)
- [ ] **Informe final de Prácticas #01** en el formato oficial de la UEA (subir a Moodle).
- [ ] **Video o exposición virtual (10 a 15 minutos)** cubriendo los 9 puntos solicitados (ver Actividad 9.2).
- [ ] **Enlace del video en anexos con permisos de acceso habilitados.**

---

## 4. Herramientas mencionadas en la guía

> *Nota:* La tabla final «Herramientas a utilizar» de la página 7 del PDF aparece vacía; a continuación se consolidan todas las herramientas referenciadas en la introducción y en las actividades.

| Categoría | Herramientas citadas en la guía |
| --- | --- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva (o similares) |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG (o equivalente) |
| **Análisis de tráfico** | Wireshark, herramientas internas del simulador, registros de sistema |
| **Revisión de seguridad web** | OWASP ZAP, Burp Suite Community, herramientas del navegador, listas de verificación manuales |
| **Laboratorios web controlados** | OWASP Juice Shop, DVWA, WebGoat (u otro laboratorio académico equivalente) |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin (u otra equivalente) |
| **Monitoreo, auditoría y logs** | Wazuh, registros del SO, eventos del servidor web, logs de BD |
| **Entorno de prácticas** | Kali Linux (uso estrictamente académico, controlado y autorizado) |

---

## 5. Análisis detallado de las actividades

### Actividad 1 — Caracterización del entorno organizacional y activos de información
- **1.1.** Seleccionar un entorno organizacional ficticio o realista (institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica).
- **1.2.** Describir contexto general: nombre (ficticio o del caso), actividad principal, número aproximado de usuarios, áreas o departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna y externa, necesidades de protección de la información.
- **1.3.** Identificar activos principales: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles, servicios en la nube (si aplica).
- **1.4.** Clasificar activos según importancia bajo criterios de **confidencialidad, integridad y disponibilidad (CID)**.
- **1.5.** Elaborar diagrama general del entorno tecnológico (usuarios, áreas, red LAN, red inalámbrica, servidores, BD, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos).

### Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1.** Describir conceptos aplicados al escenario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2.** Relacionar el escenario con estándares/modelos: ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST, buenas prácticas de gestión de riesgos y políticas internas de seguridad.
- **2.3.** Identificar medidas de seguridad física y lógica: control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado de información.
- **2.4.** Elaborar tabla que relacione: **activo → amenaza → vulnerabilidad → impacto → control de seguridad recomendado**.

### Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades
- **3.1.** Identificar amenazas internas y externas: malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2.** Caracterizar perfiles de atacantes: usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3.** Elaborar matriz básica de riesgos con: activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento recomendada.
- **3.4.** Priorizar riesgos justificando atención inmediata vs. controles preventivos, correctivos o de monitoreo.

### Actividad 4 — Seguridad para sistemas web
- **4.1.** Definir escenario de aplicación web vinculado a la organización (portal, matrículas, tienda en línea, citas, intranet, panel administrativo, API o sistema de consulta).
- **4.2.** Describir arquitectura web: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), conexión HTTPS y roles de usuarios.
- **4.3.** Identificar superficie de ataque: login, registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones y conexión con BD.
- **4.4.** Analizar vulnerabilidades críticas (referencia OWASP): inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5.** Utilizar (si está disponible) un entorno controlado: OWASP Juice Shop, DVWA, WebGoat o equivalente.
- **4.6.** Aplicar revisión básica de seguridad con OWASP ZAP, Burp Suite Community, DevTools del navegador o checklists manuales, con capturas de pantalla y explicación general (nunca sobre sistemas reales no autorizados).
- **4.7.** Proponer controles de desarrollo seguro: validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, uso de HTTPS, manejo seguro de errores, registro/monitoreo y protección de API.

### Actividad 5 — Seguridad en bases de datos
- **5.1.** Definir base de datos vinculada al escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2.** Identificar activos, amenazas y riesgos: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3.** Diseñar esquema básico de control de acceso: administradores, operativos, consulta, roles/privilegios, principio de mínimo privilegio y restricción de permisos innecesarios.
- **5.4.** Implementar o describir controles básicos (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente): creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5.** Analizar **inyección SQL** de forma preventiva (explicación conceptual + mitigaciones: validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6.** Proponer controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes (desarrollo/producción).

### Actividad 6 — Seguridad en redes LAN e inalámbricas
- **6.1.** Diseñar o simular red LAN básica vinculada al escenario (Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- **6.2.** Incluir en la topología (según alcance): router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- **6.3.** Identificar amenazas/problemáticas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualizar, configuraciones por defecto y propagación de malware.
- **6.4.** Proponer o aplicar controles LAN: VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening.
- **6.5.** Diseñar o analizar red inalámbrica segura: SSID, autenticación, cifrado WPA2/WPA3, contraseña robusta, separación de red de invitados, ubicación de AP, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6.** Comparar configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Actividad 7 — Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1.** Utilizar Wireshark, herramientas internas del simulador, registros del sistema o equivalentes en entorno propio, simulado o autorizado.
- **7.2.** Capturar o analizar tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y tráfico de pruebas internas del simulador.
- **7.3.** Interpretar cada evidencia: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4.** Complementar (cuando sea posible) con herramientas de monitoreo/logs (Wazuh, registros de SO, servidor web, logs de BD o equivalentes).
- **7.5.** Presentar capturas de pantalla claras y explicación técnica.

### Actividad 8 — Propuesta integral de seguridad informática
- **8.1.** Integrar todos los resultados previos en una propuesta unificada para la organización.
- **8.2.** Incluir obligatoriamente:
  - Descripción del escenario e inventario básico de activos.
  - Matriz de riesgos.
  - Controles físicos y lógicos.
  - Controles para aplicación web, base de datos, red LAN y red inalámbrica.
  - Políticas básicas de seguridad.
  - Recomendaciones de monitoreo, respaldo y recuperación.
  - Plan básico de respuesta ante incidentes.
- **8.3.** Elaborar **diagrama final** de la solución de seguridad propuesta indicando los principales controles incorporados.
- **8.4.** Justificar el aporte a: **confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de servicios**.

### Actividad 9 — Presentación final del proyecto
- **9.1.** Redactar el informe final en el formato correspondiente de la UEA.
- **9.2.** Preparar **video o exposición virtual de 10 a 15 minutos** que muestre:
  - Escenario organizacional seleccionado.
  - Activos de información identificados.
  - Matriz de riesgos.
  - Análisis de seguridad web.
  - Análisis de seguridad en base de datos.
  - Diseño o simulación de seguridad LAN e inalámbrica.
  - Evidencias de herramientas utilizadas.
  - Propuesta integral de seguridad.
  - Conclusiones generales.
- **9.3.** Incluir en **anexos**: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y **enlace del video con permisos habilitados**.

---

## 6. Plan de entregas parciales e incrementales

El proyecto se organiza en **4 entregas incrementales** dentro de [`entregas/`](./entregas/), alineadas con los bloques temáticos de la guía. Cada entrega cuenta con cuatro subcarpetas estandarizadas: `documento/` (informe de avance en formato UEA), `presentacion/` (diapositivas de apoyo), `guion-video/` (guion cronometrado) y `evidencias/` (diagramas, matrices, scripts y capturas).

| Entrega | Carpeta | Actividades de la guía | Enfoque | Estado |
| --- | --- | --- | --- | :---: |
| **Entrega 1** | [`entrega-01-fundamentos-y-riesgos/`](./entregas/entrega-01-fundamentos-y-riesgos/README.md) | Actividades **1, 2 y 3** | Caracterización (`UPA-CM`), activos CID, estándares, controles físicos/lógicos y riesgos | ✅ Completada (revisión) |
| **Entrega 2** | [`entrega-02-seguridad-web/`](./entregas/entrega-02-seguridad-web/README.md) | Actividad **4** *(+ avance incremental)* | Arquitectura web, superficie de ataque, OWASP, laboratorio controlado y controles | ⬜ Sin iniciar |
| **Entrega 3** | [`entrega-03-seguridad-bases-de-datos/`](./entregas/entrega-03-seguridad-bases-de-datos/README.md) | Actividad **5** *(+ avance incremental)* | Seguridad en BD, control de acceso, controles básicos, prevención SQLi y hardening | ⬜ Sin iniciar |
| **Entrega 4** | [`entrega-04-redes-y-propuesta-final/`](./entregas/entrega-04-redes-y-propuesta-final/README.md) | Actividades **6, 7, 8 y 9** *(integración final)* | Redes LAN/Wi-Fi, tráfico/monitoreo, propuesta integral, informe final y video (10–15 min) | ⬜ Sin iniciar |

---

## 7. Hoja de ruta propuesta (Semanas 1–16)

| Fase | Semanas | Entrega | Actividades / Hitos | Estado |
| --- | :---: | :---: | --- | :---: |
| **0. Preparación** | Previo | — | PDF en `guia/` ✅ · Equipo (3) ✅ · Caso anonimizado `UPA-CM` ✅ · Etiquetas definidas ✅ · Pendiente: Anexo 2 (si aplica) | ✅ Completa |
| **1. Contexto y activos** | 1–2 | Entrega 1 | Actividad 1: Caracterización, inventario (18 activos), CID y diagrama general (`.mmd`/`.svg`) | ✅ Completada |
| **2. Fundamentos y estándares** | 3–4 | Entrega 1 | Actividad 2: Conceptos base, ISO 27001/27002/27005, NIST CSF 2.0, controles físicos/lógicos y tabla `TAC-01..12` | ✅ Completada |
| **3. Riesgos y amenazas** | 5–6 | Entrega 1 | Actividad 3: 11 amenazas, 7 perfiles, matriz `5×5` (`R-01..R-12`) y priorización | ✅ Completada |
| **4. Seguridad web** | 7–8 | Entrega 2 | Actividad 4: Arquitectura, superficie de ataque, análisis OWASP, laboratorio controlado y controles | ⬜ Sin iniciar |
| **5. Seguridad en BD** | 9–10 | Entrega 3 | Actividad 5: Activos BD, control de acceso, controles básicos, prevención SQLi y controles avanzados | ⬜ Sin iniciar |
| **6. Redes LAN e inalámbricas** | 11–12 | Entrega 4 | Actividad 6: Topología LAN, controles, diseño Wi-Fi seguro y comparativa insegura vs. segura | ⬜ Sin iniciar |
| **7. Tráfico y monitoreo** | 13 | Entrega 4 | Actividad 7: Capturas (ARP/ICMP/DNS/HTTP/HTTPS/DHCP), interpretación, logs y evidencias | ⬜ Sin iniciar |
| **8. Propuesta integral** | 14–15 | Entrega 4 | Actividad 8: Integración, políticas, respaldo/recuperación, respuesta a incidentes, diagrama final y justificación | ⬜ Sin iniciar |
| **9. Informe y video final** | 16 | Entrega 4 | Actividad 9: Informe formato UEA (APA 7, fuentes ≤ 5 años), anexos, video 10–15 min y entrega en Moodle | ⬜ Sin iniciar |

*(Nota: la distribución por semanas es una propuesta operativa alineada con la indicación de la guía de desarrollar las actividades de la semana 1 a la 15 y entregar al finalizar la semana 16.)*

---

## 8. Estructura actual del repositorio

```text
2627-SI-Merino-Alexis/
├── .agents/
│   ├── rules/
│   │   └── graphify.md                       # Regla de consulta al grafo de conocimiento
│   └── workflows/
│       └── graphify.md                       # Workflow de actualización del grafo
├── graphify-out/                             # Memoria persistente del proyecto (Graphify)
│   ├── wiki/                                 # Artículos wiki generados por comunidad/concepto
│   ├── graph.json                            # Grafo de conocimiento estructurado
│   ├── graph.html                            # Visualización interactiva del grafo
│   ├── GRAPH_REPORT.md                       # Reporte resumen de comunidades y nodos clave
│   ├── manifest.json                         # Manifiesto incremental
│   └── cost.json                             # Registro de uso
├── guia/
│   └── guia-practicas-01-seguridad-informatica.pdf  # PDF oficial de la Guía de Prácticas #01
├── entregas/
│   ├── entrega-01-fundamentos-y-riesgos/     # Bloque 1: Actividades 1, 2 y 3 (Completada)
│   │   ├── documento/
│   │   │   ├── INFORME_AVANCE_01.md          # Informe formal en estructura oficial UEA
│   │   │   ├── informe-entrega-01-upa-cm.md  # Versión extensa de respaldo
│   │   │   ├── informe-entrega-01-upa-cm.pdf # Informe exportado en PDF
│   │   │   ├── seccion-02-fundamentos-estandares-controles.md
│   │   │   └── seccion-03-gestion-riesgos-amenazas.md
│   │   ├── presentacion/
│   │   │   ├── DIAPOSITIVAS_AVANCE_01.md     # 10 diapositivas Marp (16:9)
│   │   │   └── presentacion-entrega-01-upa-cm.md
│   │   ├── guion-video/
│   │   │   ├── GUION_VIDEO_AVANCE_01.md      # Guion cronometrado (6:00 min, R-01)
│   │   │   └── guion-video-entrega-01-upa-cm.md
│   │   ├── evidencias/
│   │   │   ├── 03_diagrama_general_entorno_inicial.md
│   │   │   ├── 03_diagrama_general_entorno_inicial.drawio
│   │   │   ├── 05_registro_procedencia_datos.md
│   │   │   ├── contexto-base-uea.md
│   │   │   ├── diagrama-entorno-upa-cm.mmd
│   │   │   ├── diagrama-entorno-upa-cm.svg
│   │   │   ├── inventario-activos-cid.csv
│   │   │   ├── tabla-activo-amenaza-control.csv
│   │   │   ├── matriz-riesgos-upa-cm.csv
│   │   │   └── README.md
│   │   └── README.md                         # Índice, rúbrica 10 pts y checklist Entrega 01
│   ├── entrega-02-seguridad-web/             # Bloque 2: Actividad 4 (incremental)
│   │   ├── documento/
│   │   ├── presentacion/
│   │   ├── guion-video/
│   │   ├── evidencias/
│   │   └── README.md
│   ├── entrega-03-seguridad-bases-de-datos/  # Bloque 3: Actividad 5 (incremental)
│   │   ├── documento/
│   │   ├── presentacion/
│   │   ├── guion-video/
│   │   ├── evidencias/
│   │   └── README.md
│   └── entrega-04-redes-y-propuesta-final/   # Bloque 4: Actividades 6, 7, 8 y 9 (final)
│       ├── documento/
│       ├── presentacion/
│       ├── guion-video/
│       ├── evidencias/
│       └── README.md
├── .gitattributes                            # Merge driver de Graphify
├── .gitignore                                # Exclusiones temporales y caché local
└── README.md                                 # Análisis de la guía, estado del proyecto y hoja de ruta
```

---

## 9. Próximos pasos inmediatos

1. **~~Colocar el archivo PDF original de la guía~~** ✅ (`guia/guia-practicas-01-seguridad-informatica.pdf`). Colocar también el **Anexo 2** del bloque en [`guia/`](./guia/) si aplica.
2. **Definir la empresa u organización (real o ficticia)** con la que se trabajará el caso de estudio (actividad 1.1).
3. **Confirmar la modalidad** (individual o grupo de hasta 3 integrantes).
4. **Confirmar herramientas disponibles** localmente (Draw.io, Cisco Packet Tracer, Wireshark, MySQL/PostgreSQL, OWASP ZAP/Burp, Docker/laboratorio OWASP, Wazuh, etc.) antes de iniciar la ejecución.
