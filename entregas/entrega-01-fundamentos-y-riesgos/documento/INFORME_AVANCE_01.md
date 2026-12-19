# INFORME DE AVANCE N.° 01 — COMPONENTE PRÁCTICO-EXPERIMENTAL

**UNIVERSIDAD ESTATAL AMAZÓNICA**  
**Carrera de Ingeniería en Telecomunicaciones e Informática**  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Guía de Prácticas #01 — Bloque 1: Fundamentos, Estándares y Gestión de Riesgos**

---

## 1. Datos informativos

| Campo | Detalle |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Unidad de Organización Curricular** | Profesional |
| **Asignatura / Código** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **N.° de Práctica / Avance** | Guía de Prácticas #01 — **Entrega 01 de 4** (Avance incremental) |
| **Título de la práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio (exclusivamente documental) |
| **Caso de estudio (anonimizado)** | **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)** |
| **Modalidad** | Grupal (3 integrantes) |
| **Integrantes** | 1. Alexis Efrain Merino Moya<br>2. Lilia Lucely Maya Enriquez<br>3. Cristian Paul Calva Abad |
| **Fecha de elaboración** | 18 de diciembre de 2026 |
| **Repositorio del proyecto** | `2627-SI-Merino-Alexis` |

> **Declaración ética y de resguardo:** Este informe es exclusivamente documental. No se realizaron escaneos, pruebas activas ni accesos no autorizados sobre sistemas reales. No se incluyen contraseñas, datos personales, información reservada, RUC, nombres de funcionarios ni diagramas internos de una organización real.

---

## 2. Introducción

Las instituciones de educación superior concentran activos digitales de alto valor —plataformas académicas, aulas virtuales, registros personales, información financiera y producción científica—, lo que las convierte en objetivos frecuentes de incidentes de ciberseguridad. De acuerdo con el informe de la Agencia de la Unión Europea para la Ciberseguridad, el *ransomware*, el *phishing*, el robo de credenciales y la explotación de vulnerabilidades en servicios web figuran entre las principales amenazas que afectan la confidencialidad, integridad y disponibilidad de los servicios públicos y académicos (ENISA, 2024).

Para gestionar estos riesgos de manera sistemática, las organizaciones se apoyan en estándares internacionales complementarios. **ISO/IEC 27001:2022** establece los requisitos para implementar y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en riesgos (ISO/IEC, 2022a), mientras que **ISO/IEC 27002:2022** proporciona el catálogo de controles organizacionales, de personas, físicos y tecnológicos (ISO/IEC, 2022b). Por su parte, **ISO/IEC 27005:2022** orienta la metodología de evaluación y tratamiento de riesgos (ISO/IEC, 2022c). En paralelo, el **NIST Cybersecurity Framework (CSF) 2.0** articula la defensa en seis funciones (*Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar*), facilitando la toma de decisiones alineadas con la misión institucional (Pascoe et al., 2024).

En el contexto ecuatoriano, el tratamiento de datos personales de estudiantes, docentes y funcionarios se encuentra sujeto al **Reglamento General de la Ley Orgánica de Protección de Datos Personales (LOPDP)**, expedido mediante el Decreto Ejecutivo N.° 904 (Presidencia de la República del Ecuador, 2023), lo cual refuerza la obligación de aplicar controles de acceso, cifrado, trazabilidad y recuperación ante incidentes.

El presente informe consolida las **Secciones 1, 2 y 3** de la Guía de Prácticas #01 sobre el caso modelo anonimizado **`UPA-CM`**, sentando la base organizacional, normativa y de riesgos para las siguientes entregas incrementales.

---

## 3. Objetivos

### Objetivo general
Diseñar la línea base organizacional, conceptual, normativa y de gestión de riesgos de seguridad informática para el caso modelo anonimizado **Universidad Pública Amazónica (`UPA-CM`)**, aplicando las Actividades 1, 2 y 3 de la Guía de Prácticas #01 de forma ética y exclusivamente documental.

### Objetivos específicos
1. Caracterizar el contexto general, inventariar al menos 12 activos distribuidos en las 9 categorías requeridas, clasificarlos según criterios **CID (escala 1–3)** y elaborar el diagrama general del entorno inicial.
2. Aplicar los 8 conceptos fundamentales de seguridad, vincular el caso con **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 (IG1)**, y definir 10 medidas físicas y lógicas proporcionales al presupuesto.
3. Identificar las amenazas internas/externas y los perfiles de atacantes, construir la **matriz de riesgos `5×5`** con su mapa de calor y proponer una hoja de ruta priorizada en tres horizontes (`0–30 días`, `1–3 meses` y `3–6 meses`).

---

## 4. Desarrollo (escenario, procedimiento y etiquetado de datos)

### 4.1 Escenario y procedimiento
- **Escenario de trabajo:** Práctica de escritorio (virtual) con revisión pasiva de fuentes públicas oficiales de referencia y modelado académico en formato Markdown, Mermaid, Draw.io y CSV.
- **Procedimiento:**
  1. Anonimización del caso como **`UPA-CM`** (sin RUC, nombres de autoridades ni diagramas reales).
  2. Levantamiento del contexto general, inventario de 18 activos (`ACT-01` a `ACT-18`), valoración **CID (`1–3`)** y registro de procedencia en [`../evidencias/05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md).
  3. Elaboración del diagrama general del entorno inicial en Mermaid y Draw.io indicando controles existentes y controles que **NO existen**.
  4. Mapeo de principios, estándares internacionales, medidas físicas/lógicas y tabla relacional activo–amenaza–control.
  5. Identificación de 11 amenazas, 7 perfiles de atacantes, matriz de riesgos `5×5` (`R-01` a `R-12`), mapa de calor y priorización justificada.

### 4.2 Convención de etiquetas de datos

| Etiqueta | Significado | Aplicación |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Datos confirmados en portales públicos oficiales o estándares internacionales vigentes. |
| 🟣 | **Generado** | Supuestos académicos creados para el modelado (personal TIC, segmentación interna, arquitectura simulada). |
| 🟢🟣 | **Mixto** | Elemento público real combinado con parámetros o supuestos internos modelados. |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidades, impactos, priorización y controles recomendados. |

---

## 5. Resultados

### 5.1 Sección 1 — Contexto general, inventario de activos, clasificación CID y diagrama inicial

#### Contexto general (Actividad 1.2)

| Atributo | Descripción para `UPA-CM` | Origen |
| --- | --- | :---: |
| **Nombre** | Universidad Pública Amazónica — Caso Modelo (`UPA-CM`) | 🟣 |
| **Actividad principal** | Educación superior (pregrado presencial, en línea y posgrado), investigación, vinculación y publicación científica/editorial | 🟢 |
| **Número aproximado de usuarios** | > 6,500 estudiantes de pregrado, ≈ 150–200+ docentes, personal administrativo y usuarios externos | 🟢🟣 |
| **Áreas o departamentos** | Rectorado, Vicerrectorados, Facultades, Posgrado, Investigación, Vinculación, Dirección de Gestión TIC (**10 especialistas 🟣**), Financiero, Talento Humano, DBU, Biblioteca General y Sedes | 🟢🟣 |
| **Servicios tecnológicos** | Correo/M365, SSO y restablecimiento de clave, mesa de ayuda, biblioteca virtual, software educativo, LAN/Wi-Fi y respaldo externo propuesto | 🟢🟣 |
| **Sistemas principales** | Portal institucional, `SGA/SIAD`, `EVA (Moodle)`, `SITIC`, `SIEVAL`, `RACYT`, `E-libros`, `PrePrint` y portal de posgrado/transparencia | 🟢🟣 |
| **Conectividad interna y externa** | Enlaces redundantes a internet, túneles VPN IPsec hacia 2 sedes y centro experimental, LAN segmentada (VLANs 10–50) y Wi-Fi institucional/invitados | 🟣 |
| **Necesidades de protección** | Datos personales/sensibles (LOPDP), integridad de notas y finanzas, continuidad académica y trazabilidad | 🟢🟣 |

#### Inventario y clasificación CID (Actividades 1.3 y 1.4 — Escala `1–3`)

*Criterio: `Total = C + I + D` (`3–9`) · **Crítico:** `8–9` · **Alto:** `7` · **Moderado:** `5–6` · **Bajo:** `3–4`.*

| ID | Categoría | Activo de información | C | I | D | Total | Criticidad | Origen |
| :---: | --- | --- | :-: | :-: | :-: | :-: | :---: | :---: |
| `ACT-01` | Equipos informáticos | Estaciones de trabajo administrativas | 2 | 2 | 3 | **7** | **Alto** | 🟢🟣 |
| `ACT-02` | Equipos informáticos | Equipos de laboratorios académicos y docentes | 1 | 2 | 2 | **5** | Moderado | 🟢🟣 |
| `ACT-03` | Servidores | Servidores de aplicaciones internas (virtualizados) | 3 | 3 | 3 | **9** | **Crítico** | 🟣 |
| `ACT-04` | Servidores | Servidores web públicos en DMZ | 2 | 2 | 3 | **7** | **Alto** | 🟢🟣 |
| `ACT-05` | Bases de datos | Base de datos académica principal (`SGA/SIAD`) | 3 | 3 | 3 | **9** | **Crítico** | 🟢🟣 |
| `ACT-06` | Bases de datos | Bases de datos editoriales, posgrado y respaldos locales | 2 | 3 | 2 | **7** | **Alto** | 🟢🟣 |
| `ACT-07` | Aplicaciones web | Sistema académico y aula virtual (`SGA/SIAD` y `EVA`) | 3 | 3 | 3 | **9** | **Crítico** | 🟢🟣 |
| `ACT-08` | Aplicaciones web | Sistemas internos (`SITIC`, `SIEVAL`, Mesa de Ayuda) | 2 | 3 | 2 | **7** | **Alto** | 🟢🟣 |
| `ACT-09` | Aplicaciones web | Portales editoriales (`RACYT`, `E-libros`, `PrePrint`) | 1 | 3 | 2 | **6** | Moderado | 🟢🟣 |
| `ACT-10` | Aplicaciones web | Portal de posgrado y transparencia (EP modelo) | 2 | 2 | 3 | **7** | **Alto** | 🟢🟣 |
| `ACT-11` | Sistemas de autenticación | Identidad institucional, SSO, LDAP/AD y restablecimiento | 3 | 3 | 3 | **9** | **Crítico** | 🟢🟣 |
| `ACT-12` | Información sensible | Datos personales, becas y psicología (DBU / TH) | 3 | 3 | 2 | **8** | **Crítico** | 🟢🟣 |
| `ACT-13` | Información sensible | Registros financieros, presupuesto y nómina | 3 | 3 | 2 | **8** | **Crítico** | 🟢🟣 |
| `ACT-14` | Redes LAN e inalámbricas | Red LAN segmentada y VPN sedes | 2 | 3 | 3 | **8** | **Crítico** | 🟣 |
| `ACT-15` | Redes LAN e inalámbricas | Red Wi-Fi de campus y Biblioteca General | 2 | 2 | 2 | **6** | Moderado | 🟢🟣 |
| `ACT-16` | Dispositivos móviles | Laptops, tablets y smartphones / BYOD | 2 | 1 | 2 | **5** | Moderado | 🟣 |
| `ACT-17` | Servicios en la nube | Correo y colaboración (M365/Teams) | 3 | 2 | 3 | **8** | **Crítico** | 🟢🟣 |
| `ACT-18` | Servicios en la nube | Respaldos externos cifrados (3-2-1) | 3 | 3 | 2 | **8** | **Crítico** | 🟣 |

*(Resumen: 9 Críticos [50.0%], 5 Altos [27.8%], 4 Moderados [22.2%], 0 Bajos. El diagrama general inicial —Actividad 1.5— se encuentra en [`../evidencias/03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md) y su archivo editable en [`../evidencias/03_diagrama_general_entorno_inicial.drawio`](../evidencias/03_diagrama_general_entorno_inicial.drawio)).*

---

### 5.2 Sección 2 — Fundamentos, estándares y controles

#### Resumen de estándares y medidas
- **8 conceptos aplicados** (confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad) con ejemplos concretos en [`seccion-02-fundamentos-estandares-controles.md`](./seccion-02-fundamentos-estandares-controles.md).
- **Marcos vinculados:** ISO/IEC 27001:2022 (cláusulas `4–10`), ISO/IEC 27002:2022 (`5.1`, `5.15`, `5.17`, `5.18`, `6.3`, `7.2`, `7.9`, `7.11`, `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.26`, `8.28`), NIST CSF 2.0 (`GV`, `ID`, `PR`, `DE`, `RC`) y CIS Controls v8 IG1 (`1.1`–`14.1`).
- **10 medidas físicas y lógicas** adecuadas a un presupuesto público y 10 especialistas TIC (acceso físico, UPS/climatización, MFA, respaldo 3-2-1, EDR, parches, contraseñas, logs, VLANs y cifrado).

#### Tabla relacional condensada (Actividad 2.4)

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002 / CIS IG1) | NIST CSF 2.0 | Origen |
| --- | --- | --- | --- | --- | --- | :---: |
| `ACT-11` Autenticación / SSO | Robo de credenciales | Sin MFA obligatorio | Compromiso masivo | ISO `5.17`, `8.5` · CIS `6.3–6.5` | `PR.AA-01`, `PR.AA-03` | 🟢🟣⚪ |
| `ACT-05` BD académica | Ataques a BD (SQLi) | Consultas sin parametrizar | Fuga/alteración de notas | ISO `8.2`, `8.24`, `8.28` · CIS `5.4` | `PR.AA-05`, `PR.DS-01` | 🟢🟣⚪ |
| `ACT-01`/`12` Estaciones y datos | Malware / *ransomware* | Sin EDR y parches retrasados | Cifrado y parada operativa | ISO `8.7`, `8.8`, `8.13` · CIS `10.1`, `11.2–11.3` | `PR.PS-02`, `RC.RP-01` | 🟢🟣⚪ |
| `ACT-07` Web (`SGA/EVA`) | Ataques web (OWASP) | Sin WAF y validación débil | Acceso indebido o caída | ISO `8.26`, `8.28` · CIS `7.2`, `12.1` | `PR.PS-01`, `PR.PS-02` | 🟢🟣⚪ |
| `ACT-12`/`13` DBU y finanzas | Acceso no autorizado | Sin revisión ni logs | Sanciones LOPDP y fraude | ISO `5.15`, `5.18`, `8.15` · CIS `5.1`, `8.2` | `PR.AA-05`, `DE.CM-09` | 🟢🟣⚪ |
| `ACT-15` Wi-Fi campus | Interceptación Wi-Fi | PSK compartida / sin aislar | Escucha e intrusiones | ISO `8.20`, `8.22` · CIS `12.1` | `PR.IR-01`, `PR.DS-02` | 🟢🟣⚪ |

*(Tabla completa de 12 filas y justificación detallada de controles prioritarios en [`seccion-02-fundamentos-estandares-controles.md`](./seccion-02-fundamentos-estandares-controles.md)).*

---

### 5.3 Sección 3 — Gestión del riesgo, amenazas y vulnerabilidades

Se identificaron las **11 amenazas** requeridas y los **7 perfiles de atacantes** (detalle en [`seccion-03-gestion-riesgos-amenazas.md`](./seccion-03-gestion-riesgos-amenazas.md)).

#### Matriz de riesgos `5×5` (Actividad 3.3)

| ID | Activo | Amenaza | Vulnerabilidad | P | I | Nivel | Clasificación | Tratamiento | Plazo | Origen |
| :---: | --- | --- | --- | :-: | :-: | :-: | :---: | --- | :---: | :---: |
| `R-01` | `ACT-11` SSO | Robo de credenciales / *phishing* | Sin MFA | 5 | 5 | **25** | **Crítico** | **Mitigar:** MFA + SIEM | 0–30 días | 🟢🟣⚪ |
| `R-02` | `ACT-05` BD académica | Ataques a BD | SQLi / privilegios | 4 | 5 | **20** | **Crítico** | **Mitigar:** consultas preparadas + mínimo privilegio | 0–30 días | 🟢🟣⚪ |
| `R-03` | `ACT-01`/`12` Estaciones | *Ransomware* | Sin EDR / parches | 4 | 5 | **20** | **Crítico** | **Mitigar:** EDR + respaldo 3-2-1 inmutable | 0–30 días | 🟢🟣⚪ |
| `R-04` | `ACT-07` `SGA/EVA` | Ataques web | Sin WAF | 4 | 4 | **16** | **Crítico** | **Mitigar:** WAF + TLS 1.3 + OWASP | 0–30 días | 🟢🟣⚪ |
| `R-07` | `ACT-12`/`13` DBU/Finanzas | Acceso no autorizado | Sin auditoría | 3 | 5 | **15** | **Alto** | **Mitigar:** RBAC + logs | 1–3 meses | 🟢🟣⚪ |
| `R-05` | `ACT-15` Wi-Fi campus | Interceptación Wi-Fi | PSK / sin aislar | 4 | 3 | **12** | **Alto** | **Mitigar:** 802.1X + VLAN invitados | 1–3 meses | 🟢🟣⚪ |
| `R-06` | `ACT-03` Servidores | Malas configuraciones | Sin *hardening* | 3 | 4 | **12** | **Alto** | **Mitigar:** *hardening* CIS | 1–3 meses | 🟣⚪ |
| `R-08` | `ACT-17` Correo M365 | Ingeniería social (BEC) | Sin DMARC estricto | 4 | 3 | **12** | **Alto** | **Mitigar:** SPF/DKIM/DMARC + capacitación | 1–3 meses | 🟢🟣⚪ |
| `R-09` | `ACT-14` Red LAN | Propagación lateral | Sin VLANs/ACLs | 3 | 4 | **12** | **Alto** | **Mitigar:** VLANs + ACLs + Port Security | 1–3 meses | 🟣⚪ |
| `R-11` | `ACT-16` Móviles / BYOD | Pérdida de información | Sin cifrado/MDM | 3 | 3 | **9** | **Moderado** | **Mitigar:** política BYOD + cifrado | 3–6 meses | 🟣⚪ |
| `R-10` | `ACT-06` BD editorial/EP | Pérdida de información | Sin pruebas de restore | 2 | 4 | **8** | **Moderado** | **Mitigar:** simulacros de restauración | 3–6 meses | 🟢🟣⚪ |
| `R-12` | `ACT-09` Editorial | Errores humanos | Sin doble revisión | 2 | 2 | **4** | **Bajo** | **Aceptar** con monitoreo | 3–6 meses | 🟢🟣⚪ |

#### Mapa de calor `5×5`

| P \ I | 1 | 2 | 3 | 4 | 5 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5** | 5 | 10 | 15 | 20 | **25:** `R-01` |
| **4** | 4 | 8 | **12:** `R-05`, `R-08` | **16:** `R-04` | **20:** `R-02`, `R-03` |
| **3** | 3 | 6 | **9:** `R-11` | **12:** `R-06`, `R-09` | **15:** `R-07` |
| **2** | 2 | **4:** `R-12` | 6 | **8:** `R-10` | 10 |
| **1** | 1 | 2 | 3 | 4 | 5 |

---

## 6. Conclusiones parciales

1. La caracterización del caso anonimizado **`UPA-CM`** permitió estructurar **18 activos** en las 9 categorías requeridas, donde el **50% (9 activos)** posee criticidad máxima (`8–9` en escala CID `1–3`), destacando `ACT-03`, `ACT-05`, `ACT-07` y `ACT-11`.
2. El contraste con **ISO/IEC 27001/27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 (IG1)** evidenció que controles de bajo costo y alto impacto —como MFA, mínimo privilegio, consultas preparadas, respaldo 3-2-1 inmutable y segmentación VLAN— cubren la mayoría de las brechas prioritarias con un equipo TIC de 10 especialistas.
3. La matriz de riesgos `5×5` identificó **4 riesgos críticos (`R-01..R-04`)** y **5 altos (`R-05..R-09`)**, que conforman el **75% del total** y orientan directamente las actividades técnicas de la **Entrega 02 (Seguridad web)**, **Entrega 03 (Bases de datos)** y **Entrega 04 (Redes LAN/Wi-Fi y propuesta final)**.

---

## 7. Bibliografía (Norma APA 7ma. Edición)

European Union Agency for Cybersecurity (ENISA). (2024). *ENISA threat landscape 2024*. Publications Office of the European Union. https://doi.org/10.2824/0710888

International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

International Organization for Standardization & International Electrotechnical Commission. (2022c). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC Standard No. 27005:2022). https://www.iso.org/standard/80585.html

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Presidencia de la República del Ecuador. (2023). *Reglamento General de la Ley Orgánica de Protección de Datos Personales* (Decreto Ejecutivo N.° 904, Registro Oficial Suplemento N.° 435, 13 de noviembre de 2023).

---

## 8. Anexos

| Anexo | Descripción | Enlace |
| :---: | --- | --- |
| **Anexo 1** | Registro de procedencia de datos (públicos, generados y reglas) | [`../evidencias/05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md) |
| **Anexo 2** | Diagrama general del entorno inicial (Mermaid + tabla de controles) | [`../evidencias/03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md) |
| **Anexo 3** | Diagrama general del entorno inicial (archivo editable Draw.io) | [`../evidencias/03_diagrama_general_entorno_inicial.drawio`](../evidencias/03_diagrama_general_entorno_inicial.drawio) |
| **Anexo 4** | Diagrama general propuesto (Mermaid y SVG vectorial) | [`../evidencias/diagrama-entorno-upa-cm.svg`](../evidencias/diagrama-entorno-upa-cm.svg) |
| **Anexo 5** | Inventario de activos CID (CSV) | [`../evidencias/inventario-activos-cid.csv`](../evidencias/inventario-activos-cid.csv) |
| **Anexo 6** | Tabla relacional activo–amenaza–control (CSV) | [`../evidencias/tabla-activo-amenaza-control.csv`](../evidencias/tabla-activo-amenaza-control.csv) |
| **Anexo 7** | Matriz de riesgos 5×5 (CSV) | [`../evidencias/matriz-riesgos-upa-cm.csv`](../evidencias/matriz-riesgos-upa-cm.csv) |
| **Anexo 8** | Desarrollo ampliado de la Sección 2 | [`./seccion-02-fundamentos-estandares-controles.md`](./seccion-02-fundamentos-estandares-controles.md) |
| **Anexo 9** | Desarrollo ampliado de la Sección 3 | [`./seccion-03-gestion-riesgos-amenazas.md`](./seccion-03-gestion-riesgos-amenazas.md) |
