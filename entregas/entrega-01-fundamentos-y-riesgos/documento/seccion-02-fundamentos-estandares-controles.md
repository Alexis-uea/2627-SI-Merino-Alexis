# Sección 2 — Fundamentos, modelos, estándares y controles (`UPA-CM`)

> **Caso:** Universidad Pública Amazónica — Caso Modelo (`UPA-CM`) · **Modalidad:** Exclusivamente documental.
> **Etiquetas de procedencia:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista.

---

## 2.1 Aplicación de los 8 conceptos básicos de seguridad

| # | Concepto | Ejemplo concreto aplicado a `UPA-CM` | Origen |
| :-: | --- | --- | :---: |
| 1 | **Confidencialidad** | Restringir el acceso a las fichas socioeconómicas, atenciones psicológicas (DBU) y nómina de Talento Humano únicamente a funcionarios autorizados mediante cifrado y control de acceso (LOPDP). | 🟢🟣 |
| 2 | **Integridad** | Impedir la alteración no autorizada de calificaciones, actas de grado y registros financieros en el sistema académico (`SGA/SIAD`) mediante consultas preparadas, permisos estrictos y validaciones. | 🟢🟣 |
| 3 | **Disponibilidad** | Mantener operativos el aula virtual (`EVA/Moodle`), el portal institucional y las matrículas en línea durante los picos de inicio de período académico con enlaces redundantes y respaldos. | 🟢🟣 |
| 4 | **Autenticación** | Verificar la identidad de estudiantes, docentes y administrativos en el SSO institucional y el restablecimiento de clave exigiendo contraseñas robustas y **MFA obligatorio** (propuesto). | 🟢🟣⚪ |
| 5 | **Autorización** | Aplicar mínimo privilegio (RBAC): un docente solo edita notas de sus asignaturas, un estudiante solo consulta su récord y un técnico TIC solo administra el módulo asignado. | ⚪ |
| 6 | **Trazabilidad** | Registrar con marca de tiempo (NTP) todos los inicios de sesión, cambios de notas, descargas de reportes y modificaciones en firewall o base de datos en un servidor central de logs. | 🟣⚪ |
| 7 | **No repudio** | Usar cuentas nominales individuales (prohibir cuentas compartidas) y bitácoras protegidas contra edición para que ningún usuario pueda negar un cambio ejecutado en nómina, actas o publicaciones. | ⚪ |
| 8 | **Continuidad** | Garantizar la operación ante fallas eléctricas, caída de servidores o *ransomware* mediante UPS, respaldo **3-2-1** con copia *offsite* inmutable y procedimientos de recuperación probados. | 🟣⚪ |

---

## 2.2 Relación con estándares y marcos de referencia

| Estándar / Marco | Elementos aplicados a `UPA-CM` | Aplicación concreta | Origen |
| --- | --- | --- | :---: |
| **ISO/IEC 27001:2022** | **Cláusulas 4, 5, 6 (6.1.2–6.1.3), 7, 8 (8.2–8.3), 9 y 10** | Define el contexto universitario y alcance (matriz, 2 sedes y modalidad en línea — Cl. 4), liderazgo y políticas (Cl. 5), evaluación/tratamiento de riesgos y SoA (Cl. 6), competencias/concienciación (Cl. 7), operación de controles (Cl. 8), auditoría y seguimiento (Cl. 9) y mejora continua (Cl. 10). | 🟢⚪ |
| **ISO/IEC 27002:2022** | **Controles `5.1`, `5.15`, `5.17`, `5.18`, `6.3`, `7.2`, `7.9`, `7.11`, `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.26`, `8.28`** | Materializa controles organizacionales (acceso y contraseñas), de personas (capacitación), físicos (acceso y energía) y tecnológicos (MFA, antimalware, parches, respaldos, logs, redes/VLAN, cifrado y seguridad web). | 🟢⚪ |
| **NIST CSF 2.0 (2024)** | **GV** (`GV.OC-01`, `GV.RM-01`), **ID** (`ID.AM-01`, `ID.AM-02`, `ID.RA-01`), **PR** (`PR.AA-01`, `PR.AA-03`, `PR.AA-05`, `PR.AT-01`, `PR.DS-01`, `PR.DS-02`, `PR.PS-01`, `PR.PS-02`, `PR.IR-01`), **DE** (`DE.CM-01`, `DE.CM-09`), **RC** (`RC.RP-01`) | Alinea el inventario de activos, la protección de identidades/datos/redes, el monitoreo continuo y la recuperación con los objetivos institucionales y el cumplimiento de la LOPDP. | 🟢⚪ |
| **CIS Controls v8 (IG1)** | `1.1`, `2.1`, `3.6`, `4.1`, `5.1`, `5.4`, `6.3`, `6.4`, `6.5`, `7.1`, `7.2`, `8.2`, `10.1`, `11.2`, `11.3`, `12.1`, `14.1` | Establece la línea base esencial de ciberhigiene proporcional al presupuesto público y a un equipo TIC de 10 especialistas. | 🟢⚪ |

---

## 2.3 Diez medidas de seguridad física y lógica (adecuadas al presupuesto)

| # | Tipo | Medida | Implementación proporcional en `UPA-CM` | Costo / Esfuerzo estimado | Origen |
| :-: | :---: | --- | --- | :---: | :---: |
| 1 | Física | Control de acceso al cuarto de servidores y racks | Cerradura con tarjeta/bitácora de ingreso y acceso restringido al personal TIC autorizado | Bajo | 🟣⚪ |
| 2 | Física | Protección eléctrica y ambiental básica | UPS con respaldo para servidores/switches, climatización controlada y extintor de agente limpio | Medio | 🟣⚪ |
| 3 | Lógica | Autenticación multifactor (MFA) | Habilitar MFA nativo (M365/SSO) para cuentas administrativas, docentes y accesos remotos | Bajo | 🟢🟣⚪ |
| 4 | Lógica | Copias de seguridad 3-2-1 automatizadas | Respaldo diario local + copia externa cifrada e inmutable con prueba de restauración semestral | Bajo–Medio | 🟣⚪ |
| 5 | Lógica | Antimalware / EDR centralizado | Desplegar agente de protección centralizado en estaciones administrativas, laboratorios y servidores | Medio | 🟣⚪ |
| 6 | Lógica | Gestión de parches y actualizaciones | Calendario mensual de actualizaciones (≤ 72 h para fallas críticas en portales expuestos) | Bajo | 🟣⚪ |
| 7 | Lógica | Política de contraseñas y cuentas nominales | Mínimo 12 caracteres, bloqueo por intentos y eliminación inmediata de cuentas de exfuncionarios | Bajo | 🟢🟣⚪ |
| 8 | Lógica | Registro centralizado de eventos (logs) | Recopilar logs de firewall, SSO, web y BD con NTP (herramienta *open source* o nativa) | Bajo–Medio | 🟣⚪ |
| 9 | Lógica | Segmentación de red LAN y Wi-Fi | VLANs separadas (Servidores, Admin., Académica, Wi-Fi institucional e Invitados) con ACLs básicas | Bajo | 🟣⚪ |
| 10 | Lógica | Cifrado en tránsito y reposo | HTTPS/TLS 1.3 en portales, VPN IPsec hacia sedes y cifrado de disco en laptops/respaldos | Bajo | 🟣⚪ |

---

## 2.4 Tabla relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Control → NIST CSF 2.0

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002:2022 / CIS v8 IG1) | NIST CSF 2.0 | Origen |
| --- | --- | --- | --- | --- | --- | :---: |
| `ACT-11` Autenticación / SSO | Robo de credenciales / *phishing* | Sin MFA obligatorio y recuperación débil | Compromiso masivo de cuentas | ISO `5.17`, `8.5` · CIS `6.3`, `6.4`, `6.5` | `PR.AA-01`, `PR.AA-03` | 🟢🟣⚪ |
| `ACT-05` BD académica (`SGA/SIAD`) | Ataques a BD (SQLi / abuso) | Consultas sin parametrizar y privilegios excesivos | Fuga o alteración de notas y expedientes | ISO `8.2`, `8.24`, `8.28` · CIS `5.4` | `PR.AA-05`, `PR.DS-01` | 🟢🟣⚪ |
| `ACT-01`/`ACT-12` Estaciones y datos sensibles | Malware / *ransomware* | Sin EDR y parches retrasados | Cifrado de archivos y parada operativa | ISO `8.7`, `8.8`, `8.13` · CIS `7.1`, `10.1`, `11.2`, `11.3` | `PR.PS-02`, `RC.RP-01` | 🟢🟣⚪ |
| `ACT-07` Aplicaciones web (`SGA/EVA`) | Ataques web (OWASP) | Sin WAF y validación insuficiente | Acceso indebido o caída de aulas | ISO `8.26`, `8.28` · CIS `7.2`, `12.1` | `PR.PS-01`, `PR.PS-02` | 🟢🟣⚪ |
| `ACT-12`/`ACT-13` Datos DBU y finanzas | Acceso no autorizado | Sin revisión de permisos ni auditoría | Sanciones LOPDP y fraude | ISO `5.15`, `5.18`, `8.15` · CIS `5.1`, `8.2` | `PR.AA-05`, `DE.CM-09` | 🟢🟣⚪ |
| `ACT-15` Wi-Fi campus y Biblioteca | Interceptación inalámbrica | PSK compartida, WPS activo o sin aislamiento | Escucha de tráfico e intrusiones | ISO `8.20`, `8.22` · CIS `12.1` | `PR.IR-01`, `PR.DS-02` | 🟢🟣⚪ |
| `ACT-03` Servidores virtualizados | Fallas de configuración | Sin línea base de *hardening* | Escalada de privilegios o caída | ISO `8.9`, `8.15` · CIS `4.1`, `8.2` | `PR.PS-01`, `DE.CM-09` | 🟣⚪ |
| `ACT-17` Correo y nube (M365) | Ingeniería social (BEC) | Baja concientización y correo sin DMARC estricto | Robo de sesión o fraude | ISO `6.3`, `8.5` · CIS `14.1`, `6.3` | `PR.AT-01`, `PR.AA-03` | 🟢🟣⚪ |
| `ACT-14` Red LAN matriz y sedes | Propagación lateral | Sin VLANs estrictas ni ACLs | Infección entre sedes o intrusión física | ISO `8.20`, `8.22` · CIS `12.1` | `PR.IR-01`, `DE.CM-01` | 🟣⚪ |
| `ACT-06` BD editorial/posgrado | Pérdida de información | Respaldos sin pruebas de restauración | Pérdida irreversible de registros | ISO `8.13` · CIS `11.2`, `11.3` | `RC.RP-01` | 🟢🟣⚪ |
| `ACT-16` Móviles / BYOD | Robo o extravío | Sin cifrado de disco ni bloqueo remoto | Exposición de archivos y correos | ISO `7.9`, `8.1` · CIS `3.6` | `PR.DS-01` | 🟣⚪ |
| `ACT-09` Portales editoriales | Errores humanos | Sin segregación de roles ni revisión dual | Publicación errónea o pérdida de metadatos | ISO `5.1`, `5.15`, `8.13` · CIS `5.1`, `11.2` | `GV.OC-01`, `PR.AA-05` | 🟢🟣⚪ |

---

## 2.5 Justificación de controles prioritarios (riesgos críticos)

| Riesgo crítico | Control elegido | Por qué este control y no otro (costo, esfuerzo y brecha que cierra) |
| --- | --- | --- |
| **`R-01`** Robo de credenciales / *phishing* (Score `25`) | **MFA obligatorio** (`ISO 8.5` / `CIS 6.3–6.5` / `PR.AA-03`) | **Costo bajo y alto impacto:** suele estar incluido en suites institucionales (M365/SSO) y se despliega en semanas. A diferencia de solo endurecer contraseñas o comprar filtros de correo costosos, **cierra directamente la brecha de reutilización y robo de claves**, deteniendo el acceso aun cuando la contraseña ya fue filtrada. |
| **`R-02`** Ataques a BD académica (Score `20`) | **Consultas preparadas + mínimo privilegio** (`ISO 8.2, 8.28` / `CIS 5.4` / `PR.AA-05`) | **Costo casi nulo (esfuerzo de desarrollo/configuración):** elimina la raíz de la inyección SQL y limita el daño de una cuenta comprometida. Frente a depender únicamente de un WAF perimetral (que cuesta más y puede evadirse), **corrige la causa raíz dentro de la aplicación y la BD**. |
| **`R-03`** Malware / *ransomware* (Score `20`) | **Respaldo 3-2-1 inmutable + EDR** (`ISO 8.7, 8.13` / `CIS 10.1, 11.2–11.3` / `RC.RP-01`) | **Equilibrio prevención–recuperación:** el antivirus tradicional ya no detiene *ransomware* moderno, y pagar un SOC 24/7 excede el presupuesto de un equipo de 10 especialistas. El **respaldo inmutable garantiza recuperación** sin pagar rescate, mientras que el EDR reduce la propagación inicial. |
| **`R-04`** Ataques a servicios web (Score `16`) | **Hardening/parches + WAF básico + TLS 1.3** (`ISO 8.8, 8.26` / `CIS 7.2, 12.1` / `PR.PS-02`) | **Defensa inmediata en capa expuesta:** parchear y habilitar un proxy inverso/WAF gestionado requiere inversión moderada y reduce de inmediato la explotación automatizada de bots sobre `SGA/SIAD` y `EVA` mientras se corrige el código interno de forma progresiva. |
