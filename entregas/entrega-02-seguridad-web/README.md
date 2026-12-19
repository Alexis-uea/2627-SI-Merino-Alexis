# Entrega 2 — Seguridad web

> **Estado:** ⬜ **Sin iniciar** — Pendiente de definir la empresa u organización (real o ficticia) y completar la [Entrega 1](../entrega-01-fundamentos-y-riesgos/README.md).
>
> **Tipo:** Entrega parcial e incremental (Bloque 2 de 4).

## Propósito de la etapa

Ampliar el análisis de la Entrega 1 incorporando el diseño seguro, evaluación de superficie de ataque, revisión controlada de vulnerabilidades (OWASP) y controles de desarrollo seguro para la aplicación web del escenario.

## Secciones de la guía cubiertas

### Actividad 4 — Seguridad para sistemas web
- **4.1.** Definición del escenario de aplicación web vinculado a la organización (portal institucional, matrículas, tienda en línea, citas, intranet, panel administrativo, API o sistema de consulta).
- **4.2.** Descripción de la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API si aplica, HTTPS y roles de usuarios).
- **4.3.** Identificación de la superficie de ataque (formularios de login/registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones y conexión con BD).
- **4.4.** Análisis de vulnerabilidades críticas tomando como referencia OWASP (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables y fallas de registro/monitoreo).
- **4.5.** Práctica en entorno controlado (si está disponible): OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente.
- **4.6.** Revisión básica de seguridad utilizando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, documentada con capturas de pantalla y explicación general (solo en entornos propios o autorizados).
- **4.7.** Propuesta de controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, sesiones, roles/permisos, cookies, HTTPS, manejo seguro de errores, registro/monitoreo y protección de API).

### Integración incremental
- Retoma el contexto, inventario de activos y matriz de riesgos de la **Entrega 1**, actualizando el informe con los hallazgos y controles web.

## Organización de archivos en esta entrega

| Carpeta | Contenido esperado |
| --- | --- |
| [`documento/`](./documento/) | Informe de avance incremental en formato UEA (incorpora la Actividad 4 sobre la base de la Entrega 1). |
| [`presentacion/`](./presentacion/) | Diapositivas de apoyo para exponer el Bloque 2. |
| [`guion-video/`](./guion-video/) | Guion cronometrado para la grabación del video de avance. |
| [`evidencias/`](./evidencias/) | Diagrama de arquitectura web, checklists OWASP, capturas del laboratorio controlado y resultados de herramientas de revisión. |

## Enlaces

- [Entrega anterior: Fundamentos y riesgos](../entrega-01-fundamentos-y-riesgos/README.md)
- [Volver al README principal](../../README.md)
