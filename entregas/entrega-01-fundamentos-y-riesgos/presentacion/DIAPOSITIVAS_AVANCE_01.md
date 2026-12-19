---
marp: true
theme: default
paginate: true
size: 16:9
header: "Seguridad Informática (UEA-L-UFPTI-015) · Avance 01 — UPA-CM"
footer: "Universidad Estatal Amazónica · Modelo académico anonimizado (solo documental)"
---

# Guía de Prácticas #01 — Avance 01
## Fundamentos, Estándares y Gestión de Riesgos

**Caso modelo:** Universidad Pública Amazónica (`UPA-CM`)  
**Equipo:** Alexis Merino · Lilia Maya · Cristian Calva  
**Fecha:** 18 de diciembre de 2026

> *Entrega exclusivamente documental — sin pruebas activas ni datos reales reservados.*

---

## 1. Contexto de `UPA-CM`

- **Tipo:** Institución pública de educación superior en la Amazonía ecuatoriana (matriz + 2 sedes).
- **Usuarios:** > 6,500 estudiantes, ≈ 150–200+ docentes, administrativos y externos.
- **Equipo TIC:** **10 especialistas** (Redes, Sistemas/Web, BD, Soporte y Seguridad).

> **Aviso de procedencia:** 🟢 **Público verificado:** estructura académica, sedes, población de referencia y portales web. 🟣 **Generado:** nombre `UPA-CM`, equipo de 10 especialistas y arquitectura interna simulada.

---

## 2. Hallazgos principales

| Indicador | Resultado | Lectura clave |
| --- | :---: | --- |
| **Activos inventariados** | **18** | 9 categorías cubiertas |
| **Activos Críticos (`8–9`)** | **9 (50%)** | Concentrados en BD, Web e IAM |
| **Riesgos Críticos (`16–25`)** | **4 (33%)** | `R-01` a `R-04` (atención inmediata) |
| **Riesgos Altos + Críticos** | **9 (75%)** | Prioridad para las Entregas 02–04 |

---

## 3. Activos críticos según CID (escala 1–3)

| ID | Activo | C | I | D | Total | Criticidad |
| :---: | --- | :-: | :-: | :-: | :-: | :---: |
| `ACT-05` | BD académica (`SGA/SIAD`) | 3 | 3 | 3 | **9** | Crítico |
| `ACT-07` | `SGA/SIAD` y `EVA (Moodle)` | 3 | 3 | 3 | **9** | Crítico |
| `ACT-11` | Identidad / SSO / LDAP | 3 | 3 | 3 | **9** | Crítico |
| `ACT-03` | Servidores internos | 3 | 3 | 3 | **9** | Crítico |
| `ACT-12/13` | Datos DBU, TH y finanzas | 3 | 3 | 2 | **8** | Crítico |

*(Además: `ACT-14` LAN, `ACT-17` M365 y `ACT-18` respaldo 3-2-1 = **8 Crítico**.)*

---

## 4. Arquitectura objetivo vs. brechas iniciales

![bg right:62% fit](../evidencias/diagrama-entorno-upa-cm.svg)

- **Existente:** Firewall básico, HTTPS y SSO/LDAP.
- **Brechas (ver `.drawio` inicial):** Sin WAF, IDS/IPS, MFA obligatorio, EDR ni VLANs estrictas.

*Modelo académico, no representa la red real.*

---

## 5. Estándares y controles de referencia

| Estándar | Enfoque en `UPA-CM` |
| --- | --- |
| **ISO/IEC 27001:2022** | Cláusulas `4–10` (SGSI y gestión de riesgos) |
| **ISO/IEC 27002:2022** | Controles `5.15`, `5.17`, `8.2`, `8.5`, `8.7`, `8.13`, `8.22`, `8.28` |
| **NIST CSF 2.0 (2024)** | `GV`, `ID`, `PR`, `DE`, `RC` (defensa por funciones) |
| **CIS Controls v8 (IG1)** | Línea base esencial para 10 especialistas TIC |

---

## 6. Matriz de riesgos `5×5` (top críticos)

| ID | Activo / Amenaza | P×I | Nivel |
| :---: | --- | :-: | :---: |
| `R-01` | SSO / Robo de credenciales y *phishing* | `5×5` | **25 — Crítico** |
| `R-02` | BD académica / Ataques SQLi | `4×5` | **20 — Crítico** |
| `R-03` | Estaciones / *Ransomware* | `4×5` | **20 — Crítico** |
| `R-04` | Web (`SGA/EVA`) / Ataques OWASP | `4×4` | **16 — Crítico** |
| `R-07` | DBU y finanzas / Acceso no autorizado | `3×5` | **15 — Alto** |

---

## 7. Mapa de calor `5×5`

| P \ I | 1 | 2 | 3 | 4 | 5 |
| :---: | :-: | :-: | :---: | :---: | :---: |
| **5** | 5 | 10 | 15 | 20 | **25:** `R-01` |
| **4** | 4 | 8 | **12:** `R-05, R-08` | **16:** `R-04` | **20:** `R-02, R-03` |
| **3** | 3 | 6 | **9:** `R-11` | **12:** `R-06, R-09` | **15:** `R-07` |
| **2** | 2 | **4:** `R-12` | 6 | **8:** `R-10` | 10 |
| **1** | 1 | 2 | 3 | 4 | 5 |

---

## 8. Plan de tratamiento por horizontes

| Horizonte | Riesgos | Acción principal |
| :---: | :---: | --- |
| **0–30 días** | `R-01`–`R-04` | MFA, consultas preparadas, EDR + respaldo 3-2-1, WAF/TLS 1.3 |
| **1–3 meses** | `R-05`–`R-09` | RBAC + logs, Wi-Fi 802.1X, *hardening*, DMARC, VLANs/ACLs |
| **3–6 meses** | `R-10`–`R-12` | Pruebas de restauración, BYOD/cifrado y revisión dual |

---

## 9. Conclusiones y siguiente paso

1. **`UPA-CM` documentado éticamente:** 18 activos, 12 controles y 12 riesgos trazables (🟢 / 🟣).
2. **Foco claro:** **4 riesgos críticos** se mitigan primero con controles de bajo costo y alto impacto.
3. **Siguiente entrega (02):** Seguridad web (**Actividad 4**) — arquitectura segura, OWASP y laboratorio controlado.

> *Gracias por su atención — Equipo Merino · Maya · Calva*
