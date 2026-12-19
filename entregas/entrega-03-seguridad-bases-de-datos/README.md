# Entrega 3 — Seguridad en bases de datos

> **Estado:** ⬜ **Sin iniciar** — Pendiente de definir la empresa u organización (real o ficticia) y completar las entregas previas ([Entrega 1](../entrega-01-fundamentos-y-riesgos/README.md) y [Entrega 2](../entrega-02-seguridad-web/README.md)).
>
> **Tipo:** Entrega parcial e incremental (Bloque 3 de 4).

## Propósito de la etapa

Diseñar y evaluar controles de seguridad para la base de datos asociada al escenario organizacional y su aplicación web, cubriendo control de acceso, mitigación de inyección SQL, respaldo, auditoría y hardening.

## Secciones de la guía cubiertas

### Actividad 5 — Seguridad en bases de datos
- **5.1.** Definición de la base de datos vinculada al escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2.** Identificación de activos, amenazas y riesgos asociados a la BD (información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas).
- **5.3.** Diseño del esquema básico de control de acceso (administradores, operativos, consulta, roles y privilegios, principio de mínimo privilegio y restricción de permisos innecesarios).
- **5.4.** Implementación o descripción de controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente (creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría).
- **5.5.** Análisis preventivo del riesgo de **inyección SQL** (explicación conceptual y mitigaciones: validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6.** Propuesta de controles avanzados de protección (cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes desarrollo/producción).

### Integración incremental
- Actualiza el informe acumulado articulando la capa de datos con el escenario organizacional, los riesgos (Entrega 1) y la arquitectura web (Entrega 2).

## Organización de archivos en esta entrega

| Carpeta | Contenido esperado |
| --- | --- |
| [`documento/`](./documento/) | Informe de avance incremental en formato UEA (incorpora la Actividad 5 sobre la base de las Entregas 1 y 2). |
| [`presentacion/`](./presentacion/) | Diapositivas de apoyo para exponer el Bloque 3. |
| [`guion-video/`](./guion-video/) | Guion cronometrado para la grabación del video de avance. |
| [`evidencias/`](./evidencias/) | Esquema/diagrama de BD, scripts SQL de roles/privilegios/respaldos, capturas de pruebas y matrices actualizadas. |

## Enlaces

- [Entrega anterior: Seguridad web](../entrega-02-seguridad-web/README.md)
- [Volver al README principal](../../README.md)
