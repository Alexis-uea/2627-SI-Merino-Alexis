# Sección 3 — Gestión del riesgo, amenazas y vulnerabilidades (`UPA-CM`)

> **Caso:** Universidad Pública Amazónica — Caso Modelo (`UPA-CM`) · **Modalidad:** Exclusivamente documental.
> **Etiquetas de procedencia:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista.
> **Escala de clasificación:** **Crítico:** `16–25` · **Alto:** `10–15` · **Moderado:** `5–9` · **Bajo:** `1–4` (`Nivel = Probabilidad × Impacto`).

---

## 3.1 Amenazas internas y externas aplicadas a `UPA-CM`

| # | Amenaza | Origen | Aplicación concreta en `UPA-CM` | Riesgos | Etiqueta |
| :-: | --- | :---: | --- | :---: | :---: |
| 1 | **Malware** | Mixta | Infección por *ransomware* o troyanos mediante adjuntos o memorias USB en estaciones administrativas y laboratorios. | `R-03` | 🟢🟣 |
| 2 | **Phishing** | Externa | Correos fraudulentos que suplantan el «restablecimiento de cuenta institucional» para capturar credenciales. | `R-01` | 🟢🟣 |
| 3 | **Accesos no autorizados** | Mixta | Uso indebido de permisos excesivos o intrusión en expedientes de DBU, Talento Humano o finanzas. | `R-07`, `R-09` | 🟢🟣 |
| 4 | **Pérdida de información** | Mixta | Borrado accidental, falla de disco o extravío de laptops/móviles sin respaldo verificado ni cifrado. | `R-10`, `R-11` | 🟣⚪ |
| 5 | **Robo de credenciales** | Externa | Captura de contraseñas por *phishing*, reutilización o ataques de fuerza bruta contra el SSO institucional. | `R-01` | 🟢🟣 |
| 6 | **Ingeniería social** | Mixta | Suplantación de autoridades o soporte técnico (BEC) solicitando claves, datos o transferencias. | `R-08` | 🟢⚪ |
| 7 | **Errores humanos** | Interna | Publicación equivocada de documentos, permisos mal asignados o envío de datos al destinatario erróneo. | `R-12` | 🟣⚪ |
| 8 | **Malas configuraciones** | Interna | Servicios expuestos, puertos innecesarios, claves por defecto o parches pendientes en servidores. | `R-06` | 🟣⚪ |
| 9 | **Ataques a servicios web** | Externa | Explotación de vulnerabilidades OWASP (XSS, *broken access control*, fuerza bruta) en `SGA/SIAD`, `EVA` o portales. | `R-04` | 🟢🟣 |
| 10 | **Ataques a bases de datos** | Externa/Mixta | Inyección SQL o consultas masivas abusivas sobre la base de datos académica y registros personales. | `R-02` | 🟢🟣 |
| 11 | **Interceptación Wi-Fi** | Externa/Mixta | Escucha de tráfico (*sniffing*), puntos de acceso falsos (*evil twin*) o intrusión en Wi-Fi de campus y Biblioteca. | `R-05` | 🟢🟣 |

---

## 3.2 Caracterización de perfiles de atacantes

| # | Perfil de atacante | Origen | Motivación principal | Capacidad técnica | Vector típico en `UPA-CM` | Etiqueta |
| :-: | --- | :---: | --- | :---: | --- | :---: |
| 1 | **Interno negligente** | Interno | Sin dolo (descuido o prisa) | Baja–Media | Abrir adjunto malicioso, compartir clave o perder laptop sin cifrar | ⚪ |
| 2 | **Interno malintencionado** | Interno | Lucro, venganza o curiosidad | Media–Alta | Abusar de privilegios para alterar notas o exfiltrar datos personales | ⚪ |
| 3 | **Atacante externo** | Externo | Acceso indebido o prestigio | Media–Alta | Explotar fallas OWASP en portales públicos (`SGA`, `EVA`, posgrado) | ⚪ |
| 4 | **Ciberdelincuente** | Externo | Financiera (extorsión/venta) | Alta | *Ransomware*, *phishing* masivo, BEC y robo de bases de datos | 🟢⚪ |
| 5 | **Bot automatizado** | Externo | Escaneo masivo oportunista | Baja–Media (alta escala) | *Credential stuffing*, fuerza bruta y búsqueda de paneles expuestos | 🟢⚪ |
| 6 | **Competidor desleal** | Externo | Ventaja o daño reputacional | Media | Desprestigio editorial, ingeniería social o robo de investigación | ⚪ |
| 7 | **Oportunista** | Externo/Mixto | Aprovechar fallas evidentes | Baja–Media | Conectarse a Wi-Fi mal protegido o a puerto LAN activo sin control | ⚪ |

---

## 3.3 Matriz de riesgos 5×5

| ID | Activo | Amenaza | Vulnerabilidad | Probabilidad (1–5) | Impacto (1–5) | Nivel (P×I) | Clasificación | Tratamiento (Estrategia + medida) | Plazo | Origen |
| :---: | --- | --- | --- | :-: | :-: | :-: | :---: | --- | :---: | :---: |
| `R-01` | `ACT-11` Autenticación / SSO | Robo de credenciales / *phishing* | Sin MFA obligatorio y recuperación débil | 5 | 5 | **25** | **Crítico** | **Mitigar:** MFA obligatorio en SSO/M365, bloqueo por intentos y alertas SIEM | 0–30 días | 🟢🟣⚪ |
| `R-02` | `ACT-05` BD académica (`SGA/SIAD`) | Ataques a bases de datos | Consultas no parametrizadas y privilegios excesivos | 4 | 5 | **20** | **Crítico** | **Mitigar:** consultas preparadas, mínimo privilegio, cifrado y auditoría SQL | 0–30 días | 🟢🟣⚪ |
| `R-03` | `ACT-01`/`ACT-12` Estaciones y datos sensibles | Malware (*ransomware*) | Sin EDR centralizado y parches retrasados | 4 | 5 | **20** | **Crítico** | **Mitigar:** EDR centralizado, parcheo automatizado y respaldo 3-2-1 inmutable | 0–30 días | 🟢🟣⚪ |
| `R-04` | `ACT-07` Aplicaciones web (`SGA/EVA`) | Ataques a servicios web | Sin WAF y validación insuficiente | 4 | 4 | **16** | **Crítico** | **Mitigar:** proxy inverso/WAF, TLS 1.3, cabeceras seguras y checklist OWASP | 0–30 días | 🟢🟣⚪ |
| `R-07` | `ACT-12`/`ACT-13` Datos DBU y finanzas | Accesos no autorizados | Sin revisión de permisos ni logs | 3 | 5 | **15** | **Alto** | **Mitigar:** RBAC estricto, recertificación trimestral y trazabilidad LOPDP | 1–3 meses | 🟢🟣⚪ |
| `R-05` | `ACT-15` Wi-Fi campus y Biblioteca | Interceptación Wi-Fi | PSK compartida, WPS activo o sin aislamiento | 4 | 3 | **12** | **Alto** | **Mitigar:** WPA2/WPA3-Enterprise (802.1X), desactivar WPS y VLAN invitados | 1–3 meses | 🟢🟣⚪ |
| `R-06` | `ACT-03` Servidores virtualizados | Malas configuraciones | Sin línea base de *hardening* | 3 | 4 | **12** | **Alto** | **Mitigar:** *hardening* CIS, gestión de cambios/parches y monitoreo | 1–3 meses | 🟣⚪ |
| `R-08` | `ACT-17` Correo y nube (M365) | Ingeniería social (BEC) | DMARC no estricto y baja concientización | 4 | 3 | **12** | **Alto** | **Mitigar:** SPF/DKIM/DMARC en *reject*, MFA y simulacros de *phishing* | 1–3 meses | 🟢🟣⚪ |
| `R-09` | `ACT-14` Red LAN matriz y sedes | Accesos no autorizados / propagación | Sin Port Security ni ACLs inter-VLAN | 3 | 4 | **12** | **Alto** | **Mitigar:** segmentación VLAN, ACLs inter-VLAN, Port Security y VPN IPsec | 1–3 meses | 🟣⚪ |
| `R-11` | `ACT-16` Dispositivos móviles / BYOD | Pérdida de información (robo) | Sin cifrado obligatorio ni MDM | 3 | 3 | **9** | **Moderado** | **Mitigar:** política BYOD, cifrado de disco y borrado remoto | 3–6 meses | 🟣⚪ |
| `R-10` | `ACT-06` BD editorial/posgrado | Pérdida de información | Respaldos sin pruebas de restauración | 2 | 4 | **8** | **Moderado** | **Mitigar:** automatización 3-2-1 y simulacros semestrales de restauración | 3–6 meses | 🟢🟣⚪ |
| `R-12` | `ACT-09` Portales editoriales | Errores humanos | Sin doble revisión ni segregación de roles | 2 | 2 | **4** | **Bajo** | **Aceptar** (con monitoreo): revisión dual editorial y capacitación anual | 3–6 meses | 🟢🟣⚪ |

**Resumen:** **4 Críticos** (33.3%) · **5 Altos** (41.7%) · **2 Moderados** (16.7%) · **1 Bajo** (8.3%).

---

## 3.4 Mapa de calor 5×5

| Probabilidad \ Impacto | 1 (Insignificante) | 2 (Menor) | 3 (Moderado) | 4 (Mayor) | 5 (Catastrófico) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5 — Casi seguro** | 5 (Moderado) | 10 (Alto) | 15 (Alto) | 20 (Crítico) | **25 (Crítico):** `R-01` |
| **4 — Probable** | 4 (Bajo) | 8 (Moderado) | **12 (Alto):** `R-05`, `R-08` | **16 (Crítico):** `R-04` | **20 (Crítico):** `R-02`, `R-03` |
| **3 — Posible** | 3 (Bajo) | 6 (Moderado) | **9 (Moderado):** `R-11` | **12 (Alto):** `R-06`, `R-09` | **15 (Alto):** `R-07` |
| **2 — Improbable** | 2 (Bajo) | **4 (Bajo):** `R-12` | 6 (Moderado) | **8 (Moderado):** `R-10` | 10 (Alto) |
| **1 — Raro** | 1 (Bajo) | 2 (Bajo) | 3 (Bajo) | 4 (Bajo) | 5 (Moderado) |

---

## 3.5 Priorización justificada y hoja de ruta

### Criterios de priorización
1. **Nivel de riesgo (`P×I`):** se atienden primero todos los riesgos **Críticos (`16–25`)** y luego los **Altos (`10–15`)**.
2. **Impacto en la operación y cumplimiento legal:** se da mayor peso a incidentes que paralicen clases/matrículas o expongan datos personales sujetos a la LOPDP.
3. **Costo / esfuerzo (proporcional a 10 especialistas TIC):** se priorizan controles rápidos de bajo costo y alto impacto (MFA, mínimo privilegio, parcheo, VLANs) antes que proyectos de mayor gestión (MDM/BYOD o simulacros semestrales).

### Hoja de ruta por horizontes

| Horizonte | Riesgos abordados | Acciones clave | Responsables (equipo TIC modelado) |
| :---: | :---: | --- | --- |
| **0–30 días** *(Atención inmediata)* | `R-01` (25), `R-02` (20), `R-03` (20), `R-04` (16) | Activar MFA en SSO/M365; aplicar mínimo privilegio y consultas preparadas prioritarias en BD; desplegar respaldo 3-2-1 inmutable + EDR; habilitar WAF/TLS 1.3 en portales expuestos. | Identidad/Seguridad (1), BD (2), Sistemas/Web (2), Soporte (3) |
| **1–3 meses** *(Preventivo prioritario)* | `R-07` (15), `R-05` (12), `R-06` (12), `R-08` (12), `R-09` (12) | Recertificar permisos RBAC y centralizar logs; migrar Wi-Fi a WPA2/WPA3-Enterprise + VLAN invitados; aplicar *hardening* CIS en servidores; configurar SPF/DKIM/DMARC (*reject*); segmentar LAN con VLANs, ACLs y Port Security. | Redes (2), Infraestructura/Seguridad (2), Soporte (1) |
| **3–6 meses** *(Consolidación y monitoreo)* | `R-11` (9), `R-10` (8), `R-12` (4) | Implementar política BYOD con cifrado y borrado remoto; ejecutar el primer simulacro de restauración de respaldos; formalizar revisión dual editorial y capacitación anual. | Todo el equipo TIC (10) + áreas usuarias |
