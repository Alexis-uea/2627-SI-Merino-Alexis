---
marp: true
theme: default
paginate: true
header: "Seguridad Informática (UEA-L-UFPTI-015) · Entrega 01 — UPA-CM"
footer: "Universidad Estatal Amazónica · Caso modelado anonimizado (solo documental)"
---

# Guía de Prácticas #01 — Entrega 01
## Fundamentos, Estándares y Gestión de Riesgos
### Caso modelo anonimizado: **Universidad Pública Amazónica (`UPA-CM`)**

- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
- **Integrantes:** Alexis Efrain Merino Moya · Lilia Lucely Maya Enriquez · Cristian Paul Calva Abad
- **Fecha:** 18 de diciembre de 2026

> *Nota ética: entrega exclusivamente documental; sin contraseñas, datos personales, escaneos ni diagramas internos reales.*

---

## 1. Agenda y alcance de la Entrega 01

- **Actividad 1:** Caracterización organizacional, inventario CID (18 activos) y diagrama general.
- **Actividad 2:** Fundamentos de seguridad, estándares (`ISO 27001/27002/27005`, `NIST CSF 2.0`), controles físicos/lógicos y tabla relacional.
- **Actividad 3:** 11 amenazas, 7 perfiles de atacantes, matriz de riesgos `5×5` (`R-01..R-12`) y priorización.
- **Resultados y conclusiones:** Hallazgos clave y puente hacia las Entregas 02, 03 y 04.

---

## 2. Convención de etiquetas de datos

Para asegurar transparencia en todo el análisis:

| Etiqueta | Significado | Uso en la entrega |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Portales oficiales y estándares internacionales vigentes |
| 🟣 | **Generado** | Supuestos académicos (personal TI, arquitectura simulada) |
| 🟢🟣 | **Mixto** | Elemento público real + atributos modelados |
| ⚪ | **Juicio del analista** | Valoración CID, P×I, priorización y controles |

---

## 3. Contexto general de `UPA-CM` (Act. 1.1 – 1.2)

- **Tipo:** Institución pública de educación superior en la Amazonía ecuatoriana. 🟢
- **Sedes:** Matriz principal + 2 sedes académicas desconcentradas + centro experimental. 🟢
- **Usuarios estimados:** > 6,500 estudiantes de pregrado 🟢, ≈ 150–200+ docentes 🟢, administrativos y externos. 🟢🟣
- **Personal de TI (supuesto):** **10 especialistas** (Redes: 2 · Sistemas/Web: 2 · BD: 2 · Soporte: 3 · Seguridad/Gobierno: 1). 🟣
- **Servicios críticos:** Docencia presencial/en línea (SGA/SIAD, EVA), posgrado, investigación, DBU, Biblioteca (Wi-Fi) y editorial. 🟢🟣

---

## 4. Inventario y clasificación CID (Act. 1.3 – 1.4)

**18 activos** en las **9 categorías** de la guía (escala 1–5):

| Clasificación | Prom. CID | Cantidad | % | Ejemplos clave |
| :---: | :---: | :---: | :---: | --- |
| **Crítica** | ≥ 4.30 | **9** | **50.0%** | `ACT-05` BD académica (5.00), `ACT-07` SGA/EVA (5.00), `ACT-11` IAM/SSO (5.00), `ACT-12/13` Datos sensibles/Finanzas (4.67) |
| **Alta** | 3.50–4.29 | **5** | **27.8%** | `ACT-01` Estaciones admin., `ACT-04` Web DMZ, `ACT-06` BD editorial/EP, `ACT-08` SITIC/SIEVAL, `ACT-10` Posgrado |
| **Media** | 2.50–3.49 | **4** | **22.2%** | `ACT-02` Labs, `ACT-09` Editorial pública, `ACT-15` Wi-Fi campus, `ACT-16` Móviles/BYOD |
| **Baja** | < 2.50 | **0** | **0.0%** | — |

---

## 5. Diagrama general del entorno tecnológico (Act. 1.5)

![Diagrama del entorno tecnológico UPA-CM](../evidencias/diagrama-entorno-upa-cm.svg)

*Capas: Zona externa/nube → Firewall NGFW + WAF (TLS 1.3) → DMZ y VPN IPsec (sedes) → Switch Core L3 con VLANs 10–50.* 🟢🟣⚪

---

## 6. Fundamentos de seguridad aplicados (Act. 2.1)

| Principio | Aplicación en `UPA-CM` |
| --- | --- |
| **Confidencialidad** | Cifrado y RBAC para datos personales (LOPDP), becas y nómina. |
| **Integridad** | Protección contra alteraciones en notas, finanzas y publicaciones. |
| **Disponibilidad** | Continuidad en matrículas, aulas virtuales y correo institucional. |
| **Autenticación / Autorización** | SSO institucional + **MFA obligatorio** (propuesto) y mínimo privilegio. |
| **Trazabilidad / No repudio** | Logs centralizados con NTP, cuentas únicas y evidencia auditable. |
| **Continuidad** | Respaldo **3-2-1**, enlaces redundantes y recuperación RTO/RPO. |

---

## 7. Estándares y modelos de referencia (Act. 2.2)

- **ISO/IEC 27001:2022** 🟢⚪ — Marco de gestión del SGSI, contexto, SoA y mejora continua.
- **ISO/IEC 27002:2022** 🟢⚪ — Catálogo de controles organizacionales, personas, físicos y tecnológicos.
- **ISO/IEC 27005:2022** 🟢⚪ — Metodología para evaluación y tratamiento de riesgos.
- **NIST CSF 2.0 (2024)** 🟢⚪ — Funciones: *Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar*.
- **Reglamento LOPDP Ecuador (2023)** 🟢 — Cumplimiento legal en tratamiento de datos personales.
- **Políticas internas** 🟣⚪ — Uso aceptable, contraseñas/MFA, BYOD, respaldos y respuesta a incidentes.

---

## 8. Controles físicos y lógicos clave (Act. 2.3 – 2.4)

- **Físicos:** Control de acceso biométrico/tarjeta a servidores y racks, UPS, climatización, CCTV y extintores de agente limpio. 🟣⚪
- **Lógicos:** Copias **3-2-1**, EDR centralizado, parches críticos (≤ 72 h), contraseñas + MFA, políticas de usuario, logs (12 meses), VLAN/ACLs y cifrado (TLS 1.3, VPN IPsec, AES-256). 🟢🟣⚪
- **Tabla relacional (`TAC-01..12`):** Vincula cada activo crítico con su amenaza, vulnerabilidad, impacto y control ISO 27002 / NIST CSF 2.0.

---

## 9. Amenazas (11) y perfiles de atacantes (7) (Act. 3.1 – 3.2)

- **11 amenazas cubiertas:** Malware, *phishing*, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación Wi-Fi. 🟢🟣⚪
- **7 perfiles caracterizados:** Usuario interno negligente · Usuario interno malintencionado · Atacante externo · Ciberdelincuente · Bot automatizado · Competidor desleal · Actor oportunista. ⚪
- **Referencia actual:** *Ransomware*, *phishing* y brechas de credenciales lideran el panorama (ENISA, 2024). 🟢

---

## 10. Matriz de riesgos `5×5` — Top críticos y altos (Act. 3.3)

`Score = Probabilidad (1–5) × Impacto (1–5)`

| ID | Activo / Amenaza | P×I | Nivel | Acción clave |
| :---: | --- | :-: | :---: | --- |
| `R-01` | Autenticación / Robo de credenciales y *phishing* | **25** | **Crítico** | MFA obligatorio + SIEM |
| `R-02` | BD académica / Ataques SQLi o acceso indebido | **20** | **Crítico** | Consultas preparadas + mínimo privilegio |
| `R-03` | Estaciones y datos sensibles / *Ransomware* | **20** | **Crítico** | EDR + respaldos 3-2-1 inmutables |
| `R-04` | SGA/SIAD y EVA / Ataques web (OWASP) | **16** | **Crítico** | WAF + TLS 1.3 + revisión OWASP |
| `R-07` | DBU, TH y finanzas / Acceso no autorizado | **15** | **Alto** | RBAC + recertificación + logs |

*(Además: `R-05`, `R-06`, `R-08`, `R-09` = **12 Alto** · `R-11` = 9, `R-10` = 8 Medio · `R-12` = 4 Bajo).*

---

## 11. Priorización y hoja de tratamiento (Act. 3.4)

| Prioridad | Horizonte | Riesgos | Cantidad | Enfoque |
| :---: | :---: | :---: | :---: | --- |
| **1. Atención inmediata** | 0–30 días | `R-01..R-04` | **4 (33.3%)** | Preventivo + Detectivo + Correctivo urgente |
| **2. Preventivo prioritario** | 30–90 días | `R-05..R-09` | **5 (41.7%)** | Preventivo y correctivo de red/config. |
| **3. Planificado** | 90–180 días | `R-10, R-11` | **2 (16.7%)** | Pruebas de respaldo + MDM/BYOD |
| **4. Monitoreo** | Continuo | `R-12` | **1 (8.3%)** | Revisión dual y capacitación anual |

> El **75% de los riesgos** (9 de 12) requiere intervención prioritaria (Alta o Crítica). ⚪

---

## 12. Conclusiones y siguiente entrega

1. `UPA-CM` permitió modelar un caso universitario amazónico realista y ético, **sin exponer datos sensibles ni infraestructura real**.
2. **9 de 18 activos (50%)** son críticos, concentrados en identidad, BD académica, plataformas docentes y datos personales/financieros.
3. **4 riesgos críticos** (`R-01..R-04`) marcan la prioridad inmediata alineada a **ISO/IEC 27001/27002/27005:2022**, **NIST CSF 2.0** y **LOPDP**.
4. **Siguiente paso — Entrega 02:** Profundizar en **seguridad web (Actividad 4)** con arquitectura web segura, análisis OWASP y laboratorio controlado.

---

## 13. Referencias principales (APA 7ma. Ed.)

- ENISA. (2024). *ENISA threat landscape 2024*. https://doi.org/10.2824/0710888
- ISO/IEC. (2022a). *ISO/IEC 27001:2022 — Information security management systems — Requirements*.
- ISO/IEC. (2022b). *ISO/IEC 27002:2022 — Information security controls*.
- ISO/IEC. (2022c). *ISO/IEC 27005:2022 — Guidance on managing information security risks*.
- Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. https://doi.org/10.6028/NIST.CSWP.29
- Presidencia de la República del Ecuador. (2023). *Reglamento General de la LOPDP* (Decreto Ejecutivo N.° 904, R.O. S-435).
