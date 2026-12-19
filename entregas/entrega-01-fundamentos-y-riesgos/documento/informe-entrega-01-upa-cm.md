# INFORME DE PRÁCTICA DE APLICACIÓN Y EXPERIMENTACIÓN — ENTREGA 01

## Portada

| Campo | Información |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Unidad de Organización Curricular** | Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — *Bloque 1: Fundamentos y riesgos (Entrega 01 de 4)* |
| **Título de la práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Caso de estudio (anonimizado)** | **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)** |
| **Modalidad** | Grupal (3 integrantes) |
| **Integrantes** | 1. Alexis Efrain Merino Moya<br>2. Lilia Lucely Maya Enriquez<br>3. Cristian Paul Calva Abad |
| **Duración total de la guía** | 32 horas *(avance incremental — Bloque 1)* |
| **Tipo de práctica** | Prácticas experimentales de escritorio (documental y modelado) |
| **Fecha de elaboración** | 18 de diciembre de 2026 |
| **Repositorio** | `2627-SI-Merino-Alexis` |

---

## Convención de etiquetas de datos y declaración ética

Para garantizar trazabilidad y transparencia metodológica, cada dato, tabla, diagrama y supuesto de este informe utiliza una etiqueta de origen:

| Etiqueta | Significado | Criterio de aplicación |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Información obtenida de fuentes públicas oficiales o estándares internacionales vigentes. |
| 🟣 | **Generado** | Información simulada diseñada exclusivamente para el modelado académico (personal de TI supuesto, arquitectura interna hipotética, nombres genéricos de activos). |
| 🟢🟣 | **Mixto** | Elemento real de dominio público combinado con parámetros, capacidades o dependencias simuladas. |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidades, impactos, niveles de riesgo, priorización y controles propuestos por el equipo. |

> **Declaración ética, legal y de resguardo:** Esta entrega es **exclusivamente documental**. No se han ejecutado escaneos, sondas, pruebas de intrusión ni accesos no autorizados sobre sistemas reales. Asimismo, en cumplimiento de buenas prácticas de privacidad y confidencialidad, **no se incluyen contraseñas, datos personales, información reservada, nombres de funcionarios, RUC ni diagramas de infraestructura interna real** de la institución tomada como referencia pública.

---

## 1. Introducción

La protección de los activos de información constituye un pilar estratégico para las instituciones de educación superior, dado que gestionan simultáneamente plataformas de docencia virtual, sistemas de registro académico, portales de investigación, información financiera y datos personales de miles de usuarios. En el panorama actual de amenazas, la Agencia de la Unión Europea para la Ciberseguridad destaca que el *ransomware*, los ataques de ingeniería social (*phishing*), las brechas de credenciales, las amenazas contra la disponibilidad y la explotación de vulnerabilidades en servicios web se mantienen entre los incidentes de mayor impacto para organizaciones públicas y educativas (ENISA, 2024).

Desde una perspectiva metodológica, la gestión moderna de la seguridad se apoya en sistemas estructurados de gobierno y control. La norma **ISO/IEC 27001:2022** define los requisitos para establecer, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en riesgos (ISO/IEC, 2022a), mientras que **ISO/IEC 27002:2022** cataloga los controles organizacionales, de personas, físicos y tecnológicos que materializan dicha protección (ISO/IEC, 2022b). De forma complementaria, **ISO/IEC 27005:2022** ofrece directrices específicas para identificar, analizar, evaluar y tratar riesgos de seguridad de la información (ISO/IEC, 2022c). A su vez, el **Marco de Ciberseguridad NIST 2.0** incorpora la función *Gobernar* (*Govern*) junto a *Identificar, Proteger, Detectar, Responder y Recuperar*, facilitando la alineación entre los objetivos institucionales y las decisiones técnicas de defensa (Pascoe et al., 2024).

En el ámbito normativo ecuatoriano, el tratamiento de datos personales de estudiantes, docentes, trabajadores y beneficiarios de programas de bienestar universitario se encuentra regulado por la Ley Orgánica de Protección de Datos Personales (LOPDP, publicada en el Registro Oficial Suplemento N.° 459 del 26 de mayo de 2021) y su **Reglamento General**, expedido mediante el Decreto Ejecutivo N.° 904 (Presidencia de la República del Ecuador, 2023). Esta obligación legal refuerza la necesidad de contar con inventarios actualizados de activos, controles de acceso por mínimo privilegio, cifrado, trazabilidad de accesos y planes de respuesta ante incidentes.

**Justificación:** La presente Entrega 01 desarrolla las **Actividades 1, 2 y 3** de la Guía de Prácticas #01 sobre un caso modelo anonimizado denominado **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)**, construido a partir de información pública de referencia y arquitectura interna simulada. Este bloque establece la línea base organizacional, normativa y de riesgos que alimentará de forma incremental las entregas de seguridad web (Entrega 02), seguridad en bases de datos (Entrega 03) y seguridad en redes LAN/Wi-Fi más propuesta integral final (Entrega 04).

---

## 2. Desarrollo

### Escenario de trabajo y procedimiento metodológico

- **Escenarios utilizados:** Escenario de **escritorio (virtual)** para la revisión de fuentes públicas institucionales, modelado arquitectónico, elaboración de matrices y redacción técnica, complementado con el conocimiento del entorno universitario regional como fuente contextual. 🟢🟣
- **Ubicación general de referencia:** Región Amazónica ecuatoriana (sede matriz principal, dos sedes académicas desconcentradas y un centro experimental de investigación). 🟢
- **Procedimiento seguido:**
  1. Revisión pasiva de portales públicos oficiales para identificar estructura orgánica, servicios académicos y plataformas web públicas (sin acceder a áreas autenticadas ni ejecutar pruebas).
  2. Anonimización del caso bajo la denominación `UPA-CM` y etiquetado de origen de cada dato (🟢 / 🟣 / 🟢🟣 / ⚪).
  3. Inventario de 18 activos (`ACT-01` a `ACT-18`) en las 9 categorías requeridas y clasificación según criterios CID (escala 1–5).
  4. Mapeo de principios, estándares (ISO/IEC 27001/27002/27005 y NIST CSF 2.0) y controles físicos/lógicos.
  5. Identificación de las 11 amenazas, 7 perfiles de atacantes, valoración matricial `5×5` de 12 riesgos (`R-01` a `R-12`) y priorización por niveles de tratamiento.

---

### Actividad 1 — Caracterización del entorno organizacional y activos de información

#### 1.1 Selección del entorno organizacional
Se seleccionó el caso modelo anonimizado **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)**, correspondiente a una **institución pública de educación superior** modelada con base en información pública de una universidad estatal de la Amazonía ecuatoriana y con arquitectura interna simulada. 🟢🟣

#### 1.2 Contexto general de la organización

| Atributo | Descripción para `UPA-CM` | Etiqueta |
| --- | --- | :---: |
| **Nombre del caso** | Universidad Pública Amazónica — Caso Modelo (`UPA-CM`) | 🟣 |
| **Actividad principal** | Educación superior (pregrado presencial, en línea y posgrado), investigación científica, vinculación con la sociedad, transferencia tecnológica y publicación editorial/científica | 🟢 |
| **Número aproximado de usuarios** | > 6,500 estudiantes de pregrado (≈ 6,598 en período reportado públicamente) + ≈ 150–200+ docentes + personal administrativo/trabajadores + usuarios externos (posgrado, autores, ciudadanía) | 🟢🟣 |
| **Áreas o departamentos** | Gobierno y Rectorado; Vicerrectorado Académico y Administrativo; Consejo Universitario; Facultades (Ciencias de la Vida, Ciencias de la Tierra, Modalidad en Línea); Posgrado / Empresa Pública (UEA-EP modelo); Decanatos de Investigación y Vinculación; Dirección de Gestión TIC; Dirección Financiera; Talento Humano; Planificación; Secretaría General; Cooperación; Bienestar Universitario (DBU); Biblioteca General; Direcciones Administrativas de Sedes; Medios Institucionales (Radio/TV) | 🟢 |
| **Personal de TI (supuesto)** | **10 especialistas** distribuidos en: Infraestructura y Redes (2), Sistemas y Aplicaciones Web (2), Bases de Datos y Respaldos (2), Soporte y Mesa de Ayuda (3) y Enlace de Seguridad / Gobierno TIC (1) | 🟣 |
| **Servicios tecnológicos utilizados** | Correo electrónico y suite de colaboración en nube, autenticación/restablecimiento de cuentas institucionales, mesa de ayuda, biblioteca virtual, descarga de software educativo, conectividad LAN/Wi-Fi en matriz, biblioteca y sedes, y respaldo en nube propuesto | 🟢🟣 |
| **Sistemas de información principales** | Portal institucional y de servicios por perfil, sistema de gestión académica (SGA/SIAD), entorno virtual de aprendizaje (EVA/Moodle), sistema TIC y evaluación docente (SITIC/SIEVAL), portales editoriales (revista científica, e-libros, preprints) y portal de posgrado/transparencia | 🟢🟣 |
| **Conectividad interna y externa** | Enlaces redundantes a internet hacia usuarios externos y nube; túneles VPN IPsec modelados entre matriz, dos sedes desconcentradas y centro experimental; LAN segmentada por VLAN y red Wi-Fi institucional/invitados | 🟣⚪ |
| **Necesidades de protección de la información** | Resguardar datos personales y sensibles (LOPDP), integridad de calificaciones/expedientes, confidencialidad de nómina/finanzas, continuidad académica en línea y presencial, disponibilidad de portales de matrícula y trazabilidad de accesos | 🟢⚪ |

#### 1.3 y 1.4 Inventario y clasificación de activos según criterios CID

Se utiliza una escala cuantitativa de **1 (Muy bajo) a 5 (Crítico)** para Confidencialidad (**C**), Integridad (**I**) y Disponibilidad (**D**), calculando el promedio simple para clasificar la importancia global:
- **Crítica:** promedio ≥ 4.30 · **Alta:** 3.50 – 4.29 · **Media:** 2.50 – 3.49 · **Baja:** < 2.50. ⚪

| ID | Categoría | Activo de información | Ámbito / Propietario | C | I | D | Prom. | Clasif. | Etiqueta |
| :---: | --- | --- | --- | :-: | :-: | :-: | :-: | :---: | :---: |
| `ACT-01` | Equipos informáticos | Estaciones de trabajo administrativas (rectorado, financiero, TH, DBU) | Matriz y sedes / TIC y Áreas | 4 | 4 | 4 | 4.00 | **Alta** | 🟢🟣 |
| `ACT-02` | Equipos informáticos | Equipos de laboratorios académicos y docentes | Matriz y sedes / Facultades | 2 | 3 | 4 | 3.00 | Media | 🟢🟣 |
| `ACT-03` | Servidores | Servidores de aplicaciones académicas e internas (virtualizados) | Centro de datos simulado / TIC | 4 | 5 | 5 | 4.67 | **Crítica** | 🟣 |
| `ACT-04` | Servidores | Servidores web públicos en DMZ (portal institucional y editorial) | DMZ simulada / TIC | 3 | 4 | 4 | 3.67 | **Alta** | 🟢🟣 |
| `ACT-05` | Bases de datos | Base de datos académica principal (SGA/SIAD: matrículas, notas, expedientes) | VLAN Servidores / TIC (BD) | 5 | 5 | 5 | 5.00 | **Crítica** | 🟢🟣 |
| `ACT-06` | Bases de datos | Bases de datos editoriales, posgrado y respaldos locales | VLAN Servidores / Editorial y EP | 4 | 4 | 4 | 4.00 | **Alta** | 🟢🟣 |
| `ACT-07` | Aplicaciones web | Sistema académico y aula virtual (SGA/SIAD y EVA/Moodle) | Web y servidores / Académico y TIC | 5 | 5 | 5 | 5.00 | **Crítica** | 🟢🟣 |
| `ACT-08` | Aplicaciones web | Sistemas internos de gestión y evaluación (SITIC, SIEVAL, Mesa de Ayuda) | Red interna y web / TIC | 4 | 4 | 4 | 4.00 | **Alta** | 🟢🟣 |
| `ACT-09` | Aplicaciones web | Portales de publicación científica (revistas, e-libros, preprints) | DMZ / Investigación y Editorial | 2 | 4 | 4 | 3.33 | Media | 🟢🟣 |
| `ACT-10` | Aplicaciones web | Portal de posgrado, inscripciones y transparencia (EP modelo) | DMZ / Entidad EP | 4 | 4 | 4 | 4.00 | **Alta** | 🟢🟣 |
| `ACT-11` | Sistemas de autenticación | Identidad institucional, SSO, LDAP/AD y restablecimiento de clave | VLAN Servidores / TIC | 5 | 5 | 5 | 5.00 | **Crítica** | 🟢🟣 |
| `ACT-12` | Información sensible | Datos personales, becas, fichas socioeconómicas y psicología (DBU / TH) | BD y archivos cifrados / DBU y TH | 5 | 5 | 4 | 4.67 | **Crítica** | 🟢🟣 |
| `ACT-13` | Información sensible | Registros financieros, presupuesto, POA/PAC y nómina | BD y archivos internos / Financiero | 5 | 5 | 4 | 4.67 | **Crítica** | 🟢🟣 |
| `ACT-14` | Redes LAN e inalámbricas | Red LAN segmentada (router, switch core, switches acceso, VPN sedes) | Matriz y sedes / TIC (Redes) | 4 | 4 | 5 | 4.33 | **Crítica** | 🟣 |
| `ACT-15` | Redes LAN e inalámbricas | Red inalámbrica de campus y Biblioteca General (corporativa e invitados) | Matriz y sedes / TIC y Biblioteca | 3 | 3 | 4 | 3.33 | Media | 🟢🟣 |
| `ACT-16` | Dispositivos móviles | Tablets, laptops y smartphones institucionales o BYOD | Campus y externo / Usuarios | 4 | 3 | 3 | 3.33 | Media | 🟣 |
| `ACT-17` | Servicios en la nube | Correo electrónico institucional y colaboración (suite M365/Teams) | Nube SaaS / TIC | 4 | 4 | 5 | 4.33 | **Crítica** | 🟢🟣 |
| `ACT-18` | Servicios en la nube | Respaldos externos cifrados en la nube (copia *offsite* 3-2-1) | Bóveda externa / TIC (BD) | 5 | 5 | 4 | 4.67 | **Crítica** | 🟣⚪ |

*(Archivo estructurado adjunto: [`inventario-activos-cid.csv`](../evidencias/inventario-activos-cid.csv)).*

#### 1.5 Diagrama general del entorno tecnológico

A continuación se incluye la arquitectura general **modelada y anonimizada** de `UPA-CM`, que integra usuarios, áreas, red LAN, red inalámbrica, servidores, bases de datos, aplicaciones web, conexión a internet y controles de seguridad existentes/propuestos. La versión vectorial de alta resolución está disponible en [`diagrama-entorno-upa-cm.svg`](../evidencias/diagrama-entorno-upa-cm.svg) y la fuente editable en [`diagrama-entorno-upa-cm.mmd`](../evidencias/diagrama-entorno-upa-cm.mmd).

```mermaid
flowchart TB
    subgraph EXT["Zona Externa / Internet [M]"]
        USR_EXT["Estudiantes en línea / Ciudadanos / Autores [P]"]
        CLOUD["Servicios en la Nube: M365 + Respaldo Offsite [M]"]
        ISP["ISP / Enlace Internet Redundante [G]"]
    end

    subgraph PERIM["Perímetro de Seguridad (Propuesto) [G][J]"]
        FW["Firewall Perimetral / NGFW + IPS + VPN IPsec [G][J]"]
        WAF["Reverse Proxy / WAF + HTTPS (TLS 1.3) [G][J]"]
    end

    subgraph DMZ["DMZ — Servicios Web Públicos [G]"]
        WEB["Portal Institucional, Servicios por Perfil [P]<br/>y Portales Editoriales [M]"]
        POSG["Portal de Posgrado / Transparencia (EP) [M]"]
    end

    subgraph CORE["Núcleo Interno — Matriz Principal (Simulado) [G]"]
        SW_CORE["Switch Core L3 + VLANs + ACLs [G]"]
        APP["VLAN 10: Apps (SGA/SIAD, EVA, SIEVAL) [M]"]
        IAM["VLAN 10: Identidad / SSO / MFA [M][J]"]
        DB["VLAN 10: Bases de Datos [M]"]
        MON["VLAN 10: SIEM / Logs + EDR [G][J]"]
    end

    subgraph AREAS["Áreas y Usuarios — Matriz [P][G]"]
        ADM["VLAN 20: Administrativa y Gobierno [M]"]
        ACAD["VLAN 30: Docencia, Investigación y TIC (10 esp.) [M]"]
        BIB["VLAN 40: Biblioteca y Wi-Fi WPA2/WPA3 [M][J]"]
        MOV["VLAN 50: Invitados aislados / BYOD (MDM) [G][J]"]
    end

    subgraph SEDES["Sedes Desconcentradas [P]"]
        SEDE1["Sede A (Norte) — VPN IPsec [M]"]
        SEDE2["Sede B (Sur) — VPN IPsec [M]"]
        CIPCA["Centro Experimental — VPN IPsec [M]"]
    end

    USR_EXT -->|HTTPS| ISP --> FW --> WAF
    FW <-->|TLS / SAML| CLOUD
    WAF --> WEB & POSG
    WEB -->|API filtrada| APP
    POSG -->|API / TLS| APP
    FW --> SW_CORE --> APP & IAM & MON & ADM & ACAD & BIB
    APP --> DB
    APP <--> IAM
    BIB -.->|Aislada| MOV
    SEDE1 & SEDE2 & CIPCA <-->|VPN IPsec| FW
```

---

### Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática

#### 2.1 Conceptos básicos aplicados a `UPA-CM`

| Concepto | Aplicación concreta en `UPA-CM` | Etiqueta |
| --- | --- | :---: |
| **Confidencialidad** | Garantizar que datos personales (DBU, Talento Humano), credenciales, finanzas y exámenes solo sean visibles para roles autorizados mediante cifrado y control de acceso (en línea con LOPDP). | 🟢⚪ |
| **Integridad** | Prevenir modificaciones no autorizadas en calificaciones, actas, registros presupuestarios, publicaciones científicas y configuraciones de red/servidores. | 🟢⚪ |
| **Disponibilidad** | Asegurar acceso continuo al SGA/SIAD, EVA (Moodle), correo y portales en periodos críticos de matrículas, clases en línea y evaluaciones. | 🟢⚪ |
| **Autenticación** | Verificar de forma robusta la identidad de estudiantes, docentes, administrativos y personal TIC mediante SSO institucional y autenticación multifactor (MFA propuesta). | 🟢🟣⚪ |
| **Autorización** | Aplicar control de acceso basado en roles (RBAC) y mínimo privilegio: un docente gestiona solo sus cursos, un analista de DBU solo expedientes de bienestar y un operador TIC solo su dominio. | ⚪ |
| **Trazabilidad** | Registrar eventos de inicio de sesión, cambios de notas, consultas administrativas a BD, descargas masivas y modificaciones de firewall en un repositorio centralizado de logs. | 🟣⚪ |
| **No repudio** | Garantizar evidencia auditable (logs firmados/sellados con marca de tiempo y cuentas individuales no compartidas) para que ningún usuario pueda negar acciones ejecutadas en SGA, nómina o sistemas editoriales. | ⚪ |
| **Continuidad de servicios** | Disponer de respaldos 3-2-1, enlaces de internet redundantes, recuperación ante desastres (RTO/RPO definidos) y procedimientos alternativos ante fallas de servidores o ciberataques. | 🟣⚪ |

#### 2.2 Relación con modelos y estándares de seguridad

| Estándar / Marco | Aporte aplicado al escenario `UPA-CM` | Etiqueta |
| --- | --- | :---: |
| **ISO/IEC 27001:2022** | Estructura el SGSI institucional: contexto, liderazgo, alcance (campus + sedes + modalidad en línea), evaluación de riesgos, Declaración de Aplicabilidad (SoA) y mejora continua (ISO/IEC, 2022a). | 🟢⚪ |
| **ISO/IEC 27002:2022** | Provee el catálogo de 93 controles (organizacionales, personas, físicos y tecnológicos) referenciados en la tabla relacional (`5.15`, `5.17`, `6.3`, `8.2`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.26`, `8.28`) (ISO/IEC, 2022b). | 🟢⚪ |
| **Marco de Ciberseguridad NIST CSF 2.0** | Organiza la postura de `UPA-CM` en seis funciones: **Gobernar (GV)** (políticas TIC y cumplimiento LOPDP), **Identificar (ID)** (inventario `ACT-01..18` y riesgos), **Proteger (PR)** (MFA, VLAN, WAF, capacitación), **Detectar (DE)** (SIEM/logs), **Responder (RS)** (plan de incidentes) y **Recuperar (RC)** (respaldos 3-2-1) (Pascoe et al., 2024). | 🟢⚪ |
| **Buenas prácticas de gestión de riesgos (ISO/IEC 27005:2022)** | Guía la metodología `5×5` de identificación de activos, amenazas, vulnerabilidades, cálculo de probabilidad × impacto y selección de opciones de tratamiento (mitigar, evitar, transferir, aceptar) (ISO/IEC, 2022c). | 🟢⚪ |
| **Políticas internas de seguridad** | Normativa propia recomendada: uso aceptable de TI y Wi-Fi, gestión de contraseñas y MFA, clasificación de información, política BYOD, gestión de respaldos, control de accesos y respuesta a incidentes. | 🟣⚪ |

#### 2.3 Medidas de seguridad física y lógica aplicables

| Tipo | Medida requerida por la guía | Aplicación en `UPA-CM` | Etiqueta |
| :---: | --- | --- | :---: |
| Física | **Control de acceso físico** | Acceso restringido por tarjeta/biometría y bitácora al cuarto de servidores, racks de telecomunicaciones de facultades y archivos de DBU/TH. | 🟣⚪ |
| Física | **Protección de equipos** | UPS, climatización monitoreada, protección eléctrica, extintores de agente limpio, candados de seguridad en laboratorios y CCTV en accesos críticos. | 🟣⚪ |
| Lógica | **Copias de seguridad** | Esquema **3-2-1** (3 copias, 2 medios distintos, 1 *offsite* cifrada e inmutable en nube) con pruebas semestrales de restauración. | 🟣⚪ |
| Lógica | **Antivirus o EDR** | Despliegue centralizado de EDR en estaciones administrativas, laboratorios y servidores, con alertas integradas al enlace de seguridad. | 🟣⚪ |
| Lógica | **Actualización de sistemas** | Gestión mensual de parches críticos (≤ 72 h para vulnerabilidades críticas expuestas a internet) y retiro de software sin soporte. | 🟣⚪ |
| Lógica | **Gestión de contraseñas** | Mínimo 12–14 caracteres, sin reutilización, gestor institucional para el equipo TIC, bloqueo por intentos y **MFA obligatorio**. | 🟢🟣⚪ |
| Lógica | **Políticas de usuarios** | Cuentas nominales únicas, prohibición de credenciales compartidas, capacitación anual en *phishing* e inducción obligatoria a nuevos usuarios. | 🟣⚪ |
| Lógica | **Registro de eventos** | Envío centralizado de logs (SO, IAM, web, BD, firewall, Wi-Fi) con sincronización NTP y retención mínima de 12 meses. | 🟣⚪ |
| Lógica | **Segmentación de red** | Separación lógica en DMZ y VLANs (`10` Servidores, `20` Admin, `30` Académica/TIC, `40` Wi-Fi institucional, `50` Invitados/BYOD) + ACLs inter-VLAN. | 🟣⚪ |
| Lógica | **Cifrado de información** | TLS 1.3 para todo tráfico web/API, VPN IPsec entre sedes, cifrado de disco en laptops/móviles y AES-256 en reposo para BD sensibles y respaldos. | 🟣⚪ |

#### 2.4 Tabla relacional: activo → amenaza → vulnerabilidad → impacto → control recomendado

*(Versión CSV completa en [`tabla-activo-amenaza-control.csv`](../evidencias/tabla-activo-amenaza-control.csv)).*

| ID | Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado (ISO 27002:2022 / NIST CSF 2.0) | Etiqueta |
| :---: | --- | --- | --- | --- | --- | :---: |
| `TAC-01` | `ACT-11` Autenticación / SSO / restablecimiento | Robo de credenciales y *phishing* | Sin MFA obligatorio y recuperación débil | Compromiso masivo de cuentas | MFA obligatorio, bloqueo progresivo, alertas de acceso y política de contraseñas (`5.17`, `8.5` / `PR.AA`) | 🟢🟣⚪ |
| `TAC-02` | `ACT-05` BD académica (SGA/SIAD) | Ataques a bases de datos (SQLi) | Consultas sin parametrizar y privilegios excesivos | Exfiltración o alteración de notas y expedientes | Consultas preparadas, mínimo privilegio, auditoría SQL y cifrado (`8.2`, `8.15`, `8.24` / `PR.DS`) | 🟢🟣⚪ |
| `TAC-03` | `ACT-01/12` Estaciones admin. y datos sensibles | Malware / *ransomware* | Falta de EDR y adjuntos/macros sin filtrado | Cifrado de archivos y parada operativa | EDR centralizado, parcheo, segmentación y respaldo 3-2-1 inmutable (`8.7`, `8.8`, `8.13` / `PR.PS`, `RC.RP`) | 🟢🟣⚪ |
| `TAC-04` | `ACT-07` Aplicaciones web (SGA/SIAD y EVA) | Ataques a servicios web (OWASP) | Sin WAF y validación insuficiente de entradas | Acceso indebido o caída del portal | WAF, TLS 1.3, cabeceras seguras y revisión OWASP (`8.20`, `8.26`, `8.28` / `PR.PS`) | 🟢🟣⚪ |
| `TAC-05` | `ACT-15` Wi-Fi campus y Biblioteca | Interceptación inalámbrica | PSK compartida, WPS activo o falta de aislamiento | Escucha de tráfico y accesos intrusos | WPA2/WPA3-Enterprise (802.1X), desactivar WPS y VLAN invitados (`8.20`, `8.22` / `PR.IR`) | 🟢🟣⚪ |
| `TAC-06` | `ACT-03` Servidores virtualizados | Fallas de configuración y parches | Sin línea base de *hardening* | Escalada de privilegios y movimiento lateral | *Hardening* CIS, gestión de cambios/parches y monitoreo (`8.8`, `8.9`, `8.16` / `PR.PS`, `DE.CM`) | 🟣⚪ |
| `TAC-07` | `ACT-12/13` Datos personales y finanzas | Accesos no autorizados | Sin revisión periódica de permisos ni auditoría | Sanciones LOPDP y daño reputacional | RBAC estricto, recertificación trimestral, cifrado y logs (`5.15`, `5.18`, `8.12` / `PR.AA`, `PR.DS`) | 🟢🟣⚪ |
| `TAC-08` | `ACT-17` Correo y nube (M365) | Ingeniería social (BEC) | Sin DMARC/DKIM/SPF estricto | Fraude financiero y *phishing* interno | SPF/DKIM/DMARC en *reject*, MFA y capacitación (`6.3`, `8.23` / `PR.AT`, `PR.AA`) | 🟢🟣⚪ |
| `TAC-09` | `ACT-14` Red LAN matriz y sedes | Propagación lateral / puertos expuestos | Sin 802.1X/Port Security ni ACLs | Infección entre sedes o intrusión física | VLAN, ACLs inter-VLAN, Port Security y VPN IPsec (`8.20`, `8.22` / `PR.IR`) | 🟣⚪ |
| `TAC-10` | `ACT-06` BD editorial/posgrado y respaldos | Pérdida de información | Sin pruebas periódicas de restauración | Pérdida irreversible de registros | Respaldos cifrados 3-2-1 y simulacros semestrales (`8.13` / `RC.RP`) | 🟢🟣⚪ |
| `TAC-11` | `ACT-16` Dispositivos móviles / BYOD | Pérdida o robo del dispositivo | Sin cifrado completo ni MDM | Exposición de correos y documentos | MDM/MAM con borrado remoto y cifrado de disco (`7.9`, `8.1` / `PR.AA`, `PR.DS`) | 🟣⚪ |
| `TAC-12` | `ACT-09` Portales editoriales | Errores humanos | Flujo sin revisión dual ni segregación | Publicación errónea o pérdida de metadatos | Segregación de roles, doble verificación y versionado (`5.3`, `5.15`, `8.13` / `PR.AA`) | 🟢🟣⚪ |

---

### Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades

#### 3.1 Identificación de amenazas internas y externas (11 amenazas)

| Tipo | Amenaza | Manifestación en `UPA-CM` | Riesgo asociado | Etiqueta |
| :---: | --- | --- | :---: | :---: |
| Mixta | **Malware** | Infección por *ransomware* o troyanos mediante adjuntos o USB en estaciones administrativas/laboratorios. | `R-03` | 🟢🟣 |
| Externa | **Phishing** | Correos falsos simulando «restablecimiento de cuenta institucional» para capturar credenciales. | `R-01` | 🟢🟣 |
| Mixta | **Accesos no autorizados** | Uso indebido de permisos excesivos o intrusión en datos de DBU, TH o finanzas. | `R-07`, `R-09` | 🟢🟣 |
| Mixta | **Pérdida de información** | Borrado accidental, falla de disco o robo de equipos móviles sin respaldo verificado. | `R-10`, `R-11` | 🟣⚪ |
| Externa | **Robo de credenciales** | Captura de contraseñas institucionales por *phishing*, *credential stuffing* o reutilización. | `R-01` | 🟢🟣 |
| Mixta | **Ingeniería social** | Suplantación de autoridades o soporte técnico (BEC) solicitando transferencias o claves. | `R-08` | 🟢⚪ |
| Interna | **Errores humanos** | Publicación equivocada de documentos, permisos mal asignados o envío de datos al destinatario erróneo. | `R-12` | 🟣⚪ |
| Interna | **Fallas de configuración** | Servicios expuestos, puertos innecesarios, claves por defecto o parches retrasados en servidores. | `R-06` | 🟣⚪ |
| Externa | **Ataques a servicios web** | Intentos de XSS, fuerza bruta, *broken access control* o DoS contra SGA/SIAD, EVA o portales. | `R-04` | 🟢🟣 |
| Externa/Mixta | **Ataques a bases de datos** | Inyección SQL o consultas masivas abusivas sobre registros académicos y personales. | `R-02` | 🟢🟣 |
| Externa/Mixta | **Interceptación en redes inalámbricas** | Escucha de tráfico (*sniffing*), *evil twin* o acceso intruso a Wi-Fi de campus o Biblioteca. | `R-05` | 🟢🟣 |

#### 3.2 Caracterización de perfiles de atacantes (7 perfiles)

| Perfil | Origen | Motivación principal | Capacidad técnica | Ejemplo de vector en `UPA-CM` | Etiqueta |
| --- | :---: | --- | :---: | --- | :---: |
| **Usuario interno negligente** | Interno | Sin dolo (descuido o prisa) | Baja–Media | Abrir adjunto malicioso, compartir clave o perder laptop sin cifrar | ⚪ |
| **Usuario interno malintencionado** | Interno | Venganza, lucro o curiosidad | Media–Alta | Abusar de privilegios para consultar/alterar notas o exfiltrar datos | ⚪ |
| **Atacante externo** | Externo | Acceso no autorizado / prestigio | Media–Alta | Explotar vulnerabilidad web (OWASP) en portales públicos | ⚪ |
| **Ciberdelincuente** | Externo | Financiera (extorsión/venta de datos) | Alta | *Ransomware*, BEC, *phishing* masivo y robo de bases de datos | 🟢⚪ |
| **Bot automatizado** | Externo | Escaneo masivo oportunista | Baja–Media (alta escala) | *Credential stuffing*, fuerza bruta y explotación de CMS desactualizados | 🟢⚪ |
| **Competidor desleal** | Externo | Ventaja comercial / daño reputacional | Media | Desprestigio editorial, ingeniería social o robo de investigación | ⚪ |
| **Actor oportunista** | Externo/Mixto | Aprovechar descuidos puntuales | Baja–Media | Conectarse a Wi-Fi mal protegido o a puerto LAN activo en área común | ⚪ |

#### 3.3 Matriz básica de riesgos (escala 5×5)

**Criterio de cálculo:** `Score = Probabilidad (1–5) × Impacto (1–5)` · **1–4:** Bajo · **5–9:** Medio · **10–15:** Alto · **16–25:** Crítico. ⚪

*(Versión CSV ordenada por criticidad en [`matriz-riesgos-upa-cm.csv`](../evidencias/matriz-riesgos-upa-cm.csv)).*

| ID | Activo afectado | Amenaza | Vulnerabilidad principal | P | I | Score | Nivel | Medida de tratamiento recomendada | Etiqueta |
| :---: | --- | --- | --- | :-: | :-: | :-: | :---: | --- | :---: |
| `R-01` | `ACT-11` Autenticación / SSO / restablecimiento | Robo de credenciales / *Phishing* | Sin MFA obligatorio y recuperación débil | 5 | 5 | **25** | **Crítico** | Mitigar: MFA obligatorio, bloqueo por intentos, política de contraseñas y alertas SIEM | 🟢🟣⚪ |
| `R-02` | `ACT-05` BD académica (SGA/SIAD) | Ataques a bases de datos | Consultas no parametrizadas y privilegios excesivos | 4 | 5 | **20** | **Crítico** | Mitigar: consultas preparadas, mínimo privilegio, segmentación de BD, cifrado y auditoría | 🟢🟣⚪ |
| `R-03` | `ACT-01/12` Estaciones admin. y datos personales | Malware (*ransomware*) | Sin EDR centralizado y parches retrasados | 4 | 5 | **20** | **Crítico** | Mitigar: EDR, parcheo automatizado, respaldos 3-2-1 inmutables y capacitación | 🟢🟣⚪ |
| `R-04` | `ACT-07` Aplicaciones web (SGA/SIAD y EVA) | Ataques a servicios web | Sin WAF y validación insuficiente | 4 | 4 | **16** | **Crítico** | Mitigar: WAF, TLS 1.3, cabeceras seguras y revisión OWASP periódica | 🟢🟣⚪ |
| `R-07` | `ACT-12/13` Datos personales, DBU y finanzas | Accesos no autorizados | Sin revisión de permisos ni logs | 3 | 5 | **15** | **Alto** | Mitigar: RBAC estricto, recertificación trimestral, cifrado y trazabilidad LOPDP | 🟢🟣⚪ |
| `R-05` | `ACT-15` Wi-Fi campus y Biblioteca | Interceptación inalámbrica | PSK compartida, WPS o falta de aislamiento | 4 | 3 | **12** | **Alto** | Mitigar: WPA2/WPA3-Enterprise (802.1X), desactivar WPS y VLAN invitados | 🟢🟣⚪ |
| `R-06` | `ACT-03` Servidores virtualizados | Fallas de configuración | Sin línea base de *hardening* | 3 | 4 | **12** | **Alto** | Mitigar: *hardening* CIS, gestión de parches/cambios y monitoreo | 🟣⚪ |
| `R-08` | `ACT-17` Correo y nube (M365) | Ingeniería social (BEC) | DMARC no estricto y baja concientización | 4 | 3 | **12** | **Alto** | Mitigar: SPF/DKIM/DMARC (*reject*), MFA y simulacros internos | 🟢🟣⚪ |
| `R-09` | `ACT-14` Red LAN matriz y sedes | Accesos no autorizados / propagación | Sin Port Security ni ACLs inter-VLAN | 3 | 4 | **12** | **Alto** | Mitigar: VLANs, ACLs inter-VLAN, Port Security y VPN IPsec | 🟣⚪ |
| `R-11` | `ACT-16` Dispositivos móviles / BYOD | Pérdida de información (robo) | Sin cifrado obligatorio ni MDM | 3 | 3 | **9** | Medio | Mitigar: política BYOD, MDM con borrado remoto, cifrado y bloqueo | 🟣⚪ |
| `R-10` | `ACT-06` BD editorial/posgrado y respaldos | Pérdida de información | Respaldos sin pruebas de restauración | 2 | 4 | **8** | Medio | Mitigar: esquema 3-2-1 automatizado y simulacros semestrales | 🟢🟣⚪ |
| `R-12` | `ACT-09` Portales editoriales | Errores humanos | Sin doble revisión ni segregación | 2 | 2 | **4** | Bajo | Aceptar / Monitorear: roles editoriales, revisión dual y capacitación anual | 🟢🟣⚪ |

#### 3.4 Priorización de riesgos y justificación de tratamiento

| Prioridad | Horizonte sugerido | Riesgos | Tipo de control predominante | Justificación técnica | Etiqueta |
| :---: | :---: | :---: | --- | --- | :---: |
| **1 — Atención inmediata** | 0–30 días | `R-01` (25), `R-02` (20), `R-03` (20), `R-04` (16) | **Preventivo + Detectivo + Correctivo urgente** | Comprometen la identidad central, la base de datos académica, los datos personales (LOPDP) y la continuidad de la docencia. Un incidente en cualquiera de estos cuatro puntos paraliza toda la universidad. | ⚪ |
| **2 — Preventivo prioritario** | 30–90 días | `R-07` (15), `R-05` (12), `R-06` (12), `R-08` (12), `R-09` (12) | **Preventivo y correctivo** | Reducen exposición de red (LAN/Wi-Fi), cierran brechas de configuración y fortalecen el gobierno de accesos y correo antes de que escalen a incidentes críticos. | ⚪ |
| **3 — Planificado** | 90–180 días | `R-11` (9), `R-10` (8) | **Preventivo / Correctivo programado** | Riesgos de impacto moderado cuya mitigación requiere políticas BYOD/MDM y calendario formal de pruebas de restauración. | ⚪ |
| **4 — Monitoreo** | Continuo | `R-12` (4) | **Monitoreo y concientización** | Bajo impacto confidencial y probabilidad contenida; se gestiona mediante segregación de roles, revisión dual y capacitación periódica. | ⚪ |

---

## 3. Resultados

A partir del análisis documental y modelado del caso `UPA-CM`, se obtuvieron los siguientes resultados principales:

1. **Inventario y criticidad de activos:** Se identificaron **18 activos** distribuidos en las 9 categorías exigidas por la guía. Del total, **9 activos (50.0%) son Críticos** (`ACT-03`, `ACT-05`, `ACT-07`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-17`, `ACT-18`), **5 (27.8%) son Altos** y **4 (22.2%) son Medios** (`0` bajos). Los activos con máxima puntuación CID (`5.00`) son la base de datos académica, el binomio SGA/SIAD–EVA y el sistema de identidad/SSO. 🟢🟣⚪
2. **Alineación normativa:** El escenario quedó vinculado formalmente con **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **ISO/IEC 27005:2022**, **NIST CSF 2.0** y la normativa ecuatoriana de protección de datos personales (LOPDP y su Reglamento 2023), generando **12 relaciones activo–amenaza–control** (`TAC-01` a `TAC-12`). 🟢⚪
3. **Distribución de riesgos (`n = 12`):**
   - **Críticos (16–25):** 4 riesgos (**33.3%**) — `R-01`, `R-02`, `R-03`, `R-04`.
   - **Altos (10–15):** 5 riesgos (**41.7%**) — `R-05`, `R-06`, `R-07`, `R-08`, `R-09`.
   - **Medios (5–9):** 2 riesgos (**16.7%**) — `R-10`, `R-11`.
   - **Bajos (1–4):** 1 riesgo (**8.3%**) — `R-12`.
   - El **75.0% de los riesgos (9 de 12)** se concentra en niveles Alto o Crítico, lo que evidencia que la protección prioritaria debe enfocarse en identidad/MFA, aplicaciones web, bases de datos, *endpoints* y segmentación LAN/Wi-Fi. ⚪
4. **Cobertura de la guía:** Se completaron al 100% los subpuntos de las **Actividades 1 (1.1–1.5), 2 (2.1–2.4) y 3 (3.1–3.4)**, generando insumos trazables directamente reutilizables en las Entregas 02, 03 y 04. 🟢🟣

---

## 4. Conclusiones

1. El modelado del caso anonimizado **UPA-CM** permitió caracterizar de forma realista y ética una institución de educación superior amazónica sin exponer información reservada, datos personales ni infraestructura interna real, manteniendo trazabilidad explícita mediante etiquetas de origen (🟢 / 🟣 / 🟢🟣 / ⚪).
2. La clasificación CID demostró que la mitad de los activos institucionales (**9 de 18**) posee criticidad alta/máxima, concentrando la mayor sensibilidad en la **identidad digital**, la **base de datos académica**, los **sistemas web docentes** y los **datos personales/financieros**.
3. La articulación de **ISO/IEC 27001/27002/27005:2022**, **NIST CSF 2.0** y el **Reglamento de la LOPDP (2023)** permite traducir requisitos normativos en controles físicos y lógicos concretos, auditables y proporcionales a un equipo TIC modelado de 10 especialistas.
4. La matriz de riesgos `5×5` identificó **4 riesgos críticos de atención inmediata** (`R-01` robo de credenciales/MFA, `R-02` ataques a BD, `R-03` *ransomware* y `R-04` ataques a servicios web), que definen la hoja de ruta técnica directa para la **Entrega 02 (Seguridad web)**, **Entrega 03 (Bases de datos)** y **Entrega 04 (Redes LAN/Wi-Fi y propuesta integral)**.

---

## 5. Bibliografía (Norma APA 7ma. Edición)

European Union Agency for Cybersecurity (ENISA). (2024). *ENISA threat landscape 2024*. Publications Office of the European Union. https://doi.org/10.2824/0710888

International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

International Organization for Standardization & International Electrotechnical Commission. (2022c). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC Standard No. 27005:2022). https://www.iso.org/standard/80585.html

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Presidencia de la República del Ecuador. (2023). *Reglamento General de la Ley Orgánica de Protección de Datos Personales* (Decreto Ejecutivo N.° 904, Registro Oficial Suplemento N.° 435, 13 de noviembre de 2023). *(Marco legal base: Ley Orgánica de Protección de Datos Personales, Registro Oficial Suplemento N.° 459, 26 de mayo de 2021).*

---

## 6. Anexos

| Anexo | Descripción | Archivo en el repositorio |
| :---: | --- | --- |
| **Anexo A** | Registro de las 21 URLs públicas oficiales consultadas como referencia base del caso anonimizado. | [`../evidencias/contexto-base-uea.md`](../evidencias/contexto-base-uea.md) |
| **Anexo B** | Diagrama general del entorno tecnológico de `UPA-CM` (fuente editable Mermaid y exportación vectorial SVG). | [`../evidencias/diagrama-entorno-upa-cm.mmd`](../evidencias/diagrama-entorno-upa-cm.mmd) · [`../evidencias/diagrama-entorno-upa-cm.svg`](../evidencias/diagrama-entorno-upa-cm.svg) |
| **Anexo C** | Inventario de 18 activos clasificados bajo criterios CID (CSV estructurado). | [`../evidencias/inventario-activos-cid.csv`](../evidencias/inventario-activos-cid.csv) |
| **Anexo D** | Tabla relacional activo → amenaza → vulnerabilidad → impacto → control (CSV estructurado). | [`../evidencias/tabla-activo-amenaza-control.csv`](../evidencias/tabla-activo-amenaza-control.csv) |
| **Anexo E** | Matriz de 12 riesgos (`5×5`), perfiles de atacantes y priorización (CSV estructurado). | [`../evidencias/matriz-riesgos-upa-cm.csv`](../evidencias/matriz-riesgos-upa-cm.csv) |
| **Anexo F** | Índice de evidencias de la Entrega 01 y convención de etiquetas. | [`../evidencias/README.md`](../evidencias/README.md) |
