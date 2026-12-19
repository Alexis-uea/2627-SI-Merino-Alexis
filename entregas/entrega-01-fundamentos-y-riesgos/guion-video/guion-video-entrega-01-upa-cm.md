# Guion cronometrado de video — Entrega 01 (`UPA-CM`)

- **Duración objetivo:** **9:00 minutos** *(entrega parcial de avance — reparto equitativo de 3:00 min por integrante; el video final de Entrega 04 durará 10–15 min).*
- **Integrantes (3):**
  - **Alexis Efrain Merino Moya** (`00:00 – 03:00`): Portada, alcance ético, contexto y diagrama general (Actividad 1).
  - **Lilia Lucely Maya Enriquez** (`03:00 – 06:00`): Fundamentos, estándares, controles físicos/lógicos y tabla relacional (Actividad 2).
  - **Cristian Paul Calva Abad** (`06:00 – 09:00`): Amenazas, perfiles de atacantes, matriz de riesgos `5×5`, priorización y conclusiones (Actividad 3).
- **Apoyo visual:** [`../presentacion/presentacion-entrega-01-upa-cm.md`](../presentacion/presentacion-entrega-01-upa-cm.md) y [`../evidencias/diagrama-entorno-upa-cm.svg`](../evidencias/diagrama-entorno-upa-cm.svg).

> **Recomendación de grabación:** Grabar con cámara o pantalla compartida en 1080p, audio claro y transiciones sin pausas largas. Mantener el enfoque ético (no mencionar datos personales ni infraestructura interna real).

---

## Bloque 1 — Alexis Efrain Merino Moya (`00:00 – 03:00`)

| Tiempo | Diapositiva | Locución sugerida |
| :---: | :---: | --- |
| `00:00 – 00:35` | Slide 1 (Portada) | «Buenos días/tardes. Somos Alexis Merino, Lilia Maya y Cristian Calva, estudiantes de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. Presentamos la Entrega 01 de la Guía de Prácticas #01 de Seguridad Informática, enfocada en fundamentos, estándares y gestión de riesgos sobre un caso modelo anonimizado denominado Universidad Pública Amazónica, UPA-CM.» |
| `00:35 – 01:05` | Slide 2 y 3 (Agenda y etiquetas) | «Esta entrega es exclusivamente documental: no incluye pruebas activas, contraseñas ni datos internos reales. Para mantener transparencia metodológica, cada dato lleva una etiqueta de origen: verde para información pública verificada, morado para supuestos generados del modelo académico, mixto cuando se combinan ambos y blanco para el juicio del analista.» |
| `01:05 – 01:45` | Slide 4 (Contexto UPA-CM) | «UPA-CM modela una institución pública de educación superior amazónica con sede matriz, dos sedes desconcentradas y un centro experimental. Atiende a más de 6,500 estudiantes de pregrado, más de 150 a 200 docentes, personal administrativo y usuarios externos. Como supuesto académico, la Dirección de Gestión TIC cuenta con 10 especialistas distribuidos en redes, sistemas web, bases de datos, soporte y un enlace de seguridad.» |
| `01:45 – 02:20` | Slide 5 (Inventario CID) | «En la Actividad 1 inventariamos 18 activos distribuidos en las 9 categorías de la guía y los evaluamos con criterios de confidencialidad, integridad y disponibilidad en escala del 1 al 5. Nueve activos —el 50%— resultaron críticos, encabezados con puntuación máxima de 5.00 por la base de datos académica, las plataformas SGA/SIAD y EVA, y el sistema de identidad institucional.» |
| `02:20 – 03:00` | Slide 6 (Diagrama SVG) | «En el diagrama general observamos la arquitectura propuesta por capas: los usuarios externos y la nube se conectan mediante enlaces redundantes al perímetro con firewall NGFW y WAF con TLS 1.3. En la DMZ residen los portales públicos; las sedes se enlazan por VPN IPsec; y el núcleo interno se segmenta en VLANs separadas para servidores, áreas administrativas, docencia/TIC, Wi-Fi de campus e invitados aislados. Doy paso a Lilia para los fundamentos y estándares.» |

---

## Bloque 2 — Lilia Lucely Maya Enriquez (`03:00 – 06:00`)

| Tiempo | Diapositiva | Locución sugerida |
| :---: | :---: | --- |
| `03:00 – 04:00` | Slide 7 (Fundamentos) | «Gracias, Alexis. En la Actividad 2 aterrizamos los ocho principios de seguridad al contexto universitario. La confidencialidad protege expedientes de bienestar, talento humano y finanzas; la integridad resguarda notas, actas y publicaciones; y la disponibilidad sostiene los periodos de matrícula y aulas virtuales. Además, la autenticación se refuerza con SSO y MFA propuesto, la autorización se basa en mínimo privilegio, la trazabilidad y el no repudio se garantizan mediante logs centralizados con cuentas únicas, y la continuidad se apoya en respaldos 3-2-1.» |
| `04:00 – 05:00` | Slide 8 (Estándares) | «Relacionamos este escenario con marcos internacionales vigentes: ISO/IEC 27001:2022 para estructurar el SGSI, ISO/IEC 27002:2022 para seleccionar controles concretos, e ISO/IEC 27005:2022 para la gestión de riesgos. Asimismo, usamos las seis funciones del NIST CSF 2.0 —Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar— y consideramos el Reglamento General de la LOPDP del Ecuador de 2023 para el resguardo de datos personales.» |
| `05:00 – 06:00` | Slide 9 (Controles físicos/lógicos y tabla) | «Identificamos medidas físicas como control de acceso biométrico a servidores, UPS, climatización y CCTV; y medidas lógicas como EDR, parcheo oportuno, gestión de contraseñas con MFA, segmentación VLAN, cifrado TLS 1.3 y AES-256, y retención de logs. Todo quedó consolidado en nuestra tabla relacional de 12 filas (`TAC-01` a `TAC-12`), que conecta cada activo con su amenaza, vulnerabilidad, impacto y control ISO 27002 o NIST CSF. Continúa Cristian con la gestión de riesgos.» |

---

## Bloque 3 — Cristian Paul Calva Abad (`06:00 – 09:00`)

| Tiempo | Diapositiva | Locución sugerida |
| :---: | :---: | --- |
| `06:00 – 06:45` | Slide 10 (Amenazas y perfiles) | «Gracias, Lilia. En la Actividad 3 cubrimos las 11 amenazas solicitadas —desde malware, phishing y robo de credenciales hasta ataques web, inyección SQL e interceptación inalámbrica— alineadas con el reporte ENISA 2024. También caracterizamos los 7 perfiles de atacantes, diferenciando entre usuarios internos negligentes o malintencionados, atacantes externos, ciberdelincuentes, bots automatizados, competidores desleales y actores oportunistas.» |
| `06:45 – 07:45` | Slide 11 (Matriz `5×5`) | «Con una matriz de probabilidad por impacto en escala 5 por 5 valoramos 12 riesgos (`R-01` a `R-12`). Cuatro resultaron críticos: `R-01`, robo de credenciales por phishing sin MFA con 25 puntos; `R-02`, ataques a la base de datos académica con 20; `R-03`, malware y ransomware con 20; y `R-04`, ataques web OWASP con 16. Además, cinco riesgos se ubicaron en nivel alto, dos en nivel medio y uno en nivel bajo.» |
| `07:45 – 08:25` | Slide 12 (Priorización) | «El 75% de los riesgos se concentra en niveles alto o crítico. Por ello, definimos una priorización escalonada: atención inmediata de 0 a 30 días para los cuatro riesgos críticos; controles preventivos prioritarios de 30 a 90 días para red, servidores, correo y accesos; acciones planificadas de 90 a 180 días para respaldos y dispositivos móviles; y monitoreo continuo para errores humanos de bajo impacto.» |
| `08:25 – 09:00` | Slide 13 y 14 (Conclusiones y referencias) | «En conclusión, la Entrega 01 establece una base documental, ética y trazable que identifica exactamente dónde concentrar las defensas de UPA-CM con un equipo de 10 especialistas TIC. Nuestras referencias principales cumplen la norma APA 7ma edición y son posteriores a 2022. En la Entrega 02 profundizaremos en la seguridad de las aplicaciones web y las buenas prácticas OWASP. Muchas gracias por su atención.» |

---

## Checklist previo a grabar
- [ ] Probar compartir pantalla mostrando el SVG [`diagrama-entorno-upa-cm.svg`](../evidencias/diagrama-entorno-upa-cm.svg) en el minuto `02:20`.
- [ ] Verificar que la duración total quede entre `08:45` y `09:30`.
- [ ] Subir el video con permisos de visualización habilitados y enlazarlo en el informe final.
