# Registro de procedencia de datos — `UPA-CM` (Entrega 01)

> **Propósito:** Documentar de forma auditable qué datos de la **Sección 1 (Contexto general, inventario de activos y clasificación CID)** provienen de fuentes públicas verificadas (🟢) y cuáles fueron generados para el modelado académico (🟣), incluyendo la razón de plausibilidad de cada supuesto y las reglas de generación aplicadas.
>
> **Etiquetas:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista.

---

## 1. Datos públicos verificados (🟢)

| ID | Dato registrado | Categoría | Fuente pública oficial | Fecha de consulta |
| :---: | --- | --- | --- | :---: |
| `DP-01` | Estructura de institución pública de educación superior en la Amazonía ecuatoriana con matriz principal, 2 sedes desconcentradas (norte y sur) y centro experimental | Contexto | Portales oficiales `uea.edu.ec/web/v2/?page_id=19398` y `page_id=28685` | 2026-12-18 |
| `DP-02` | Actividad principal: docencia (pregrado presencial, en línea y posgrado), investigación, vinculación y publicación científica/editorial | Contexto | `uea.edu.ec/web/v2/`, `page_id=12027`, `page_id=11654`, `amazonicaep.ec` | 2026-12-18 |
| `DP-03` | Población estudiantil de referencia: > 6,500 estudiantes de pregrado (≈ 6,598 en período reportado) y ≈ 150–200+ docentes | Usuarios | Informes públicos de Rendición de Cuentas / SIAD (referencia pública) | 2026-12-18 |
| `DP-04` | Áreas y unidades académicas/administrativas: Rectorado, Vicerrectorados, Facultades (Ciencias de la Vida, Ciencias de la Tierra, Modalidad en Línea), Decanatos, Dirección de Gestión TIC, DBU, Biblioteca General, Financiero, Talento Humano, Planificación y Secretaría General | Áreas | `uea.edu.ec/web/v2/?page_id=4512`, `page_id=13873`, `page_id=13943`, `page_id=18720`, `page_id=22760`, `page_id=22538`, `page_id=70354`, `page_id=34427`, `page_id=12930` | 2026-12-18 |
| `DP-05` | Servicios web públicos identificados: portal institucional, servicios por perfil, restablecimiento de cuenta, RACYT, E-libros, PrePrint y portal de posgrado/transparencia | Sistemas web | `uea.edu.ec/web/v2/`, `page_id=5600`, `revistas.uea.edu.ec`, `elibros.uea.edu.ec`, `preprints.uea.edu.ec`, `amazonicaep.ec` | 2026-12-18 |
| `DP-06` | Plataformas académicas y TIC de referencia: SIAD/SGA, EVA (Moodle), SITIC, SIEVAL, correo/Microsoft 365 y Mesa de Ayuda | Sistemas / Nube | Portales y referencias públicas institucionales de `uea.edu.ec` | 2026-12-18 |
| `DP-07` | Servicio de internet y red Wi-Fi disponible en la Biblioteca General y espacios académicos | Conectividad | `uea.edu.ec/web/v2/?page_id=12930` | 2026-12-18 |
| `DP-08` | Marco normativo aplicable en Ecuador: LOPDP (R.O. S-459, 2021) y su Reglamento General (Decreto Ejecutivo N.° 904, R.O. S-435, 2023) | Protección | Registro Oficial del Ecuador / SPDP | 2026-12-18 |

---

## 2. Datos generados para el modelado académico (🟣)

| ID | Dato generado | Categoría | Valor / Descripción modelada | Razón de plausibilidad |
| :---: | --- | --- | --- | --- |
| `DG-01` | Nombre anonimizado del caso | Identificación | `Universidad Pública Amazónica — Caso Modelo (UPA-CM)` | Protege la confidencialidad y evita asociar diagramas internos hipotéticos con infraestructura real. |
| `DG-02` | Tamaño del equipo de TI | Personal TIC | 10 especialistas (Redes: 2, Sistemas/Web: 2, Bases de datos: 2, Soporte: 3, Enlace de seguridad: 1) | Proporción razonable (~1 especialista por cada 650–700 usuarios) para una universidad pública mediana con 3 sedes y modalidad en línea. |
| `DG-03` | Topología interna de red y segmentación VLAN | Redes LAN/Wi-Fi | Switch Core L3 + VLAN 10 (Servidores), 20 (Admin.), 30 (Académica/TIC), 40 (Wi-Fi institucional), 50 (Invitados/BYOD) | Patrón estándar de buenas prácticas universitarias para aislar servidores, usuarios administrativos e invitados. |
| `DG-04` | Enlaces redundantes y túneles VPN IPsec | Conectividad | Doble ISP en matriz y túneles VPN IPsec hacia las dos sedes y centro experimental | Arquitectura típica de continuidad operativa para conectar campus distribuidos sin exponer tráfico interno a internet. |
| `DG-05` | Centro de datos virtualizado y DMZ lógica | Servidores | Clúster interno de aplicaciones y DMZ separada para portales públicos | Esquema habitual en instituciones educativas medianas para optimizar hardware y separar servicios expuestos. |
| `DG-06` | Dispositivos móviles / BYOD gestionados | Dispositivos | Laptops, tablets y smartphones institucionales o BYOD de docentes y directivos | Refleja el uso real de movilidad académica en campus y sedes desconcentradas. |
| `DG-07` | Bóveda de respaldos *offsite* en la nube | Nube | Esquema 3-2-1 con copia externa cifrada e inmutable | Práctica estándar ISO/IEC 27002 (`8.13`) para mitigar *ransomware* y pérdida de datos. |
| `DG-08` | Valores de C, I, D (escala 1–3) y criticidad | Clasificación CID | Puntajes asignados por activo (`ACT-01` a `ACT-18`) | Basados en juicio experto (⚪) según sensibilidad de datos, impacto en docencia y obligaciones LOPDP. |

---

## 3. Reglas de generación y resguardo aplicadas

1. **No inclusión de información sensible:** Queda prohibido registrar contraseñas, tokens, claves API, correos personales, números de cédula, RUC, nombres de funcionarios o datos internos reservados.
2. **Separación estricta entre lo público y lo simulado:** Todo dato que no provenga de una fuente pública verificada se etiqueta obligatoriamente como 🟣 (*generado*) o 🟢🟣 (*mixto*).
3. **Coherencia técnica y proporcionalidad:** Los supuestos generados deben ser realistas para una universidad pública mediana con 10 especialistas TIC, sin sobredimensionar infraestructura (p. ej., no se asumen centros de datos de nivel *hyperscale* ni SOC 24/7 propio).
4. **Enfoque ético:** Ningún dato técnico de arquitectura interna fue obtenido mediante escaneos, sondas, *fingerprinting* ni acceso a sistemas autenticados.
5. **Reproducibilidad:** Toda valoración CID (`1–3`) y clasificación de criticidad se acompaña de una justificación breve de una frase y se mantiene trazable entre el informe, el inventario y la matriz de riesgos.
