# Diagrama general del entorno inicial — `UPA-CM` (Actividad 1.5)

> **Advertencia metodológica:** *Modelo académico, no representa la red real.*

---

## 1. Diagrama en Mermaid (estado inicial / línea base)

```mermaid
flowchart TB
    %% Diagrama general del entorno inicial — UPA-CM
    %% modelo académico, no representa la red real

    subgraph EXT["Salida a Internet y Usuarios Externos"]
        USR_EXT["Usuarios externos 🟢<br/>Estudiantes en línea · Ciudadanos · Autores"]
        CLOUD["Servicios en la nube 🟢🟣<br/>Correo / M365 / Teams"]
        ISP["Salida a Internet (ISP) 🟣<br/>Enlace principal sin redundancia formal"]
    end

    subgraph PERIM["Perímetro de Seguridad"]
        FW_EX["Firewall perimetral básico (EXISTENTE) 🟣"]
        NO_WAF["❌ NO EXISTE: WAF / Proxy inverso dedicado 🟣⚪"]
        NO_IDS["❌ NO EXISTE: IDS/IPS perimetral 🟣⚪"]
    end

    subgraph DMZ["Zona Web Pública (DMZ simulada) 🟣"]
        WEB["Aplicaciones Web Públicas 🟢🟣<br/>Portal institucional · Revistas · E-libros · Preprints · Posgrado"]
    end

    subgraph LAN["Red LAN Interna — Matriz (plana / segmentación parcial) 🟣"]
        SW["Switch Principal / Switches de Acceso 🟣"]
        NO_VLAN["❌ NO EXISTE: Segmentación estricta VLAN + ACLs + Port Security 🟣⚪"]

        subgraph AREAS["Usuarios y Áreas 🟢🟣"]
            ADM["Área Administrativa y Gobierno 🟢<br/>Rectorado · Vicerrectorados · Financiero · TH · DBU"]
            ACAD["Área Académica y TIC 🟢🟣<br/>Facultades · Labs · Equipo TIC (10 esp.)"]
            BIB["Biblioteca General 🟢<br/>Estaciones y acceso estudiantil"]
        end

        subgraph WIFI["Red Wi-Fi (Biblioteca y Campus) 🟢🟣"]
            AP["Puntos de Acceso Wi-Fi 🟢🟣<br/>(PSK / sin aislamiento estricto)"]
            MOV["Dispositivos móviles / BYOD 🟣"]
            NO_8021X["❌ NO EXISTE: 802.1X / WPA3-Enterprise ni VLAN invitados aislada 🟣⚪"]
        end

        subgraph SRV["Servidores y Bases de Datos 🟣"]
            APP["Servidores de Aplicaciones 🟢🟣<br/>SGA/SIAD · EVA (Moodle) · SITIC · SIEVAL"]
            IAM["Sistema de Autenticación 🟢🟣<br/>SSO / LDAP / Restablecimiento clave"]
            DB["Bases de Datos 🟢🟣<br/>BD Académica · BD Editorial/Posgrado"]
            NO_MFA["❌ NO EXISTE: MFA obligatorio 🟣⚪"]
            NO_EDR["❌ NO EXISTE: EDR centralizado 🟣⚪"]
            NO_SIEM["❌ NO EXISTE: SIEM / Logs centralizados 🟣⚪"]
            NO_BKP["❌ NO EXISTE: Respaldo 3-2-1 offsite inmutable 🟣⚪"]
        end
    end

    USR_EXT -->|HTTPS| ISP
    ISP --> FW_EX
    FW_EX <-->|TLS| CLOUD
    FW_EX --> WEB
    WEB -->|Consultas| APP
    FW_EX --> SW
    SW --> ADM
    SW --> ACAD
    SW --> BIB
    SW --> AP
    AP -.-> MOV
    SW --> APP
    SW --> IAM
    APP --> DB
    APP <--> IAM

    classDef missing fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,stroke-dasharray: 5 5,color:#7f1d1d
    classDef existing fill:#dcfce7,stroke:#15803d,stroke-width:1.5px,color:#14532d
    class NO_WAF,NO_IDS,NO_VLAN,NO_8021X,NO_MFA,NO_EDR,NO_SIEM,NO_BKP missing
    class FW_EX existing
```

---

## 2. Resumen de controles existentes vs. controles que NO existen

| Estado | Control | Ámbito | Origen |
| :---: | --- | --- | :---: |
| ✅ Existente | Firewall perimetral básico y HTTPS en portales públicos | Perímetro / Web | 🟢🟣 |
| ✅ Existente | Autenticación centralizada básica (SSO/LDAP) y restablecimiento de clave | Identidad | 🟢🟣 |
| ❌ **NO existe** | WAF / Proxy inverso dedicado | Perímetro / Web | 🟣⚪ |
| ❌ **NO existe** | IDS / IPS perimetral | Perímetro | 🟣⚪ |
| ❌ **NO existe** | Segmentación estricta por VLANs, ACLs inter-VLAN y Port Security | Red LAN | 🟣⚪ |
| ❌ **NO existe** | Wi-Fi 802.1X / WPA3-Enterprise ni VLAN aislada de invitados | Red Wi-Fi | 🟣⚪ |
| ❌ **NO existe** | MFA obligatorio en cuentas institucionales y privilegiadas | Identidad | 🟣⚪ |
| ❌ **NO existe** | EDR centralizado en estaciones y servidores | Endpoints / Servidores | 🟣⚪ |
| ❌ **NO existe** | SIEM / correlación centralizada de logs | Monitoreo | 🟣⚪ |
| ❌ **NO existe** | Respaldo 3-2-1 automatizado con copia *offsite* inmutable | Continuidad / BD | 🟣⚪ |

---

## 3. Leyenda de procedencia

- 🟢 **Público verificado:** Datos confirmados en portales oficiales públicos de referencia.
- 🟣 **Generado:** Elementos creados para el modelado académico (topología interna, firewall básico, ausencia de controles avanzados).
- 🟢🟣 **Mixto:** Servicio real público enriquecido con supuestos de arquitectura interna.
- ⚪ **Juicio del analista:** Identificación de brechas y controles ausentes prioritarios.

> **Nota:** *Modelo académico, no representa la red real.* Archivo editable complementario en [`03_diagrama_general_entorno_inicial.drawio`](./03_diagrama_general_entorno_inicial.drawio).
