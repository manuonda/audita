# 🔍 Audita — audita.nirv.app

> Gestión de inspecciones, activos y hallazgos para equipos en campo.  
> Plataforma multi-tenant SaaS · nirv.app ecosystem

---

## 📌 Visión del producto

**Audita** es una plataforma web para gestionar inspecciones periódicas sobre instalaciones físicas y sus activos. Cuando un criterio de inspección no se cumple, el sistema genera automáticamente un **caso** (hallazgo) que se trackea hasta su resolución y verificación.

Cada organización configura el vocabulario del sistema según su industria — sin desarrollo custom.

---

## 🏗️ Jerarquía de entidades

```
Organización
  └── Sitio              (instalación física)
        └── Activo        (elemento con QR único)
              └── Protocolo     (template de inspección)
                    └── Inspección    (instancia ejecutada)
                          └── Criterio       (ítem del checklist)
                                └── Evidencia       (foto / texto / valor)
                                      └── Caso    (si criterio no cumple)
                                            └── Bitácora del caso
```

---

## ⚙️ Vocabulario configurable por organización

Cada organización puede renombrar las entidades desde el panel admin:

| Entidad base   | Municipalidad     | Empresa industrial      | Retail              |
|----------------|-------------------|-------------------------|---------------------|
| Sitio          | Dependencia       | Planta                  | Sucursal            |
| Activo         | Elemento          | Equipo                  | Instalación         |
| Protocolo      | Tipo relevamiento | Plan de mantenimiento   | Auditoría operativa |
| Inspección     | Relevamiento      | Orden de trabajo        | Visita de control   |
| Caso           | Observación       | Hallazgo                | Desvío              |

La configuración vive en `OrgConfig` — la app lee las etiquetas en runtime. El modelo de datos no cambia.

---

## 👥 Roles

| Rol         | Descripción                                                    |
|-------------|----------------------------------------------------------------|
| `admin`     | Configura sitios, activos, protocolos, usuarios y etiquetas    |
| `supervisor`| Dashboard, reasignación de casos, verificación de cierres      |
| `tecnico`   | Ejecuta inspecciones en campo, gestiona sus casos asignados    |
| `auditor`   | Solo lectura — consulta historial e informes                   |

---

## 🔄 Flujo principal

```
Admin configura protocolo con criterios
    → Asigna protocolo a sitio/activo con frecuencia
    → Sistema genera inspección programada
    → Técnico recibe notificación

Técnico en campo:
    → Escanea QR del activo
    → Completa checklist criterio por criterio
    → Sube foto de evidencia si hay incumplimiento
    → Firma en pantalla y envía

Sistema automáticamente:
    → Calcula score de la inspección
    → Genera Caso por cada criterio con resultado "no_cumple"
    → Notifica al supervisor

Supervisor:
    → Ve casos nuevos en el dashboard
    → Reasigna, ajusta prioridad y fecha límite

Técnico asignado:
    → Actualiza estado del caso
    → Documenta avance en la bitácora
    → Sube evidencia de cierre

Supervisor verifica:
    → Revisa evidencia
    → Marca caso como "verificado" → ciclo cerrado
```

---

## 🗄️ Modelo de datos (PostgreSQL)

### Tablas principales

```sql
organizations          -- tenant principal
org_configs            -- etiquetas personalizadas por org
sites                  -- sitios / instalaciones
assets                 -- activos con qr_code único
protocols              -- templates de inspección
protocol_criteria      -- ítems del checklist por protocolo
inspections            -- instancias ejecutadas
criteria_evidence      -- respuesta por criterio en una inspección
cases                  -- hallazgos generados por incumplimientos
case_logs              -- bitácora de cada caso
users                  -- usuarios con rol y zonas asignadas
```

### Campos clave por entidad

**organizations**
```sql
id UUID PK
name VARCHAR
slug VARCHAR UNIQUE
plan VARCHAR        -- free | pro | enterprise
active BOOLEAN
created_at TIMESTAMP
```

**org_configs**
```sql
org_id UUID FK
label_site VARCHAR DEFAULT 'Sitio'
label_asset VARCHAR DEFAULT 'Activo'
label_protocol VARCHAR DEFAULT 'Protocolo'
label_inspection VARCHAR DEFAULT 'Inspección'
label_criteria VARCHAR DEFAULT 'Criterio'
label_case VARCHAR DEFAULT 'Caso'
```

**sites**
```sql
id UUID PK
org_id UUID FK
name VARCHAR
type VARCHAR
zone VARCHAR
address TEXT
latitude DECIMAL
longitude DECIMAL
supervisor_id UUID FK
active BOOLEAN
```

**assets**
```sql
id UUID PK
site_id UUID FK
name VARCHAR
type VARCHAR
serial_number VARCHAR
qr_code VARCHAR UNIQUE
installation_date DATE
useful_life_months INT
active BOOLEAN
```

**protocols**
```sql
id UUID PK
org_id UUID FK
name VARCHAR
description TEXT
frequency VARCHAR   -- daily|weekly|monthly|quarterly|yearly|once
applies_to VARCHAR  -- site | asset
requires_signature BOOLEAN
active BOOLEAN
```

**protocol_criteria**
```sql
id UUID PK
protocol_id UUID FK
order INT
description TEXT
response_type VARCHAR  -- boolean | text | numeric | photo
photo_required_on_fail BOOLEAN
weight INT
generates_case_on_fail BOOLEAN
```

**inspections**
```sql
id UUID PK
protocol_id UUID FK
site_id UUID FK
asset_id UUID FK
technician_id UUID FK
status VARCHAR        -- pending|in_progress|completed|overdue
scheduled_date DATE
started_at TIMESTAMP
finished_at TIMESTAMP
score DECIMAL
signature_base64 TEXT
general_notes TEXT
latitude DECIMAL
longitude DECIMAL
```

**criteria_evidence**
```sql
id UUID PK
inspection_id UUID FK
criteria_id UUID FK
result VARCHAR        -- complies | non_compliant | partial
text_value TEXT
photo_url VARCHAR
notes TEXT
```

**cases**
```sql
id UUID PK
org_id UUID FK
evidence_id UUID FK
title VARCHAR
description TEXT
priority VARCHAR      -- low | medium | high | critical
status VARCHAR        -- open|in_progress|resolved|verified|closed
assignee_id UUID FK
due_date DATE
root_cause TEXT
closing_evidence_url VARCHAR
created_at TIMESTAMP
updated_at TIMESTAMP
```

**case_logs**
```sql
id UUID PK
case_id UUID FK
user_id UUID FK
type VARCHAR          -- comment | status_change | reassignment | escalation
content TEXT
previous_status VARCHAR
new_status VARCHAR
created_at TIMESTAMP
```

---

## 🛠️ Stack técnico

### Backend — Spring Boot 3.x

```
Arquitectura: Hexagonal (Ports & Adapters)

src/main/java/app/nirv/audita/
  ├── domain/
  │     ├── model/          -- entidades puras (Organization, Site, Asset...)
  │     ├── port/
  │     │     ├── in/       -- casos de uso (use cases)
  │     │     └── out/      -- repositorios (interfaces)
  │     └── service/        -- lógica de negocio
  │
  ├── application/
  │     └── usecase/        -- implementaciones de casos de uso
  │           ├── CreateInspectionUseCase
  │           ├── ExecuteInspectionUseCase
  │           ├── CloseInspectionUseCase
  │           ├── CreateCaseUseCase
  │           └── ResolveCaseUseCase
  │
  └── infrastructure/
        ├── adapter/
        │     ├── in/rest/  -- controllers REST
        │     └── out/
        │           ├── persistence/  -- JPA repositories
        │           └── storage/      -- S3/R2 adapter
        └── config/         -- Security, MultiTenancy, OpenAPI
```

**Dependencias principales:**
```xml
spring-boot-starter-web
spring-boot-starter-data-jpa
spring-boot-starter-security
spring-boot-starter-validation
postgresql
flyway-core
jjwt
lombok
mapstruct
```

**Multi-tenancy:** filtrado por `org_id` en cada query vía interceptor. JWT incluye `org_id` y `role` en los claims.

### Frontend — Angular 17+

```
src/app/
  ├── core/
  │     ├── auth/           -- guards, interceptors, JWT
  │     ├── services/       -- API clients
  │     └── models/         -- interfaces TypeScript
  │
  ├── shared/
  │     └── components/     -- UI reutilizable
  │
  └── features/
        ├── admin/          -- ABM sitios, activos, protocolos, usuarios
        ├── supervisor/     -- dashboard, casos, reportes
        └── technician/     -- inspecciones, checklist, mis casos
```

**PWA habilitada** para uso offline básico desde mobile.

### Base de datos

```
PostgreSQL 15+
  ├── Supabase (opción managed, free tier para MVP)
  └── o RDS en AWS Lightsail
```

### Storage

```
Cloudflare R2    -- fotos de evidencia, PDFs exportados
                 -- gratis hasta 10 GB
```

---

## 📁 Estructura del repositorio

```
audita/
  ├── backend/              -- Spring Boot
  │     ├── src/
  │     ├── pom.xml
  │     └── Dockerfile
  │
  ├── frontend/             -- Angular
  │     ├── src/
  │     ├── package.json
  │     └── Dockerfile
  │
  ├── infra/
  │     ├── docker-compose.yml
  │     └── nginx/
  │           └── audita.conf
  │
  └── README.md
```

---

## 🚀 Casos de uso del MVP

```
✅ ABM Sitios
✅ ABM Activos con generación de QR
✅ ABM Protocolos con criterios
✅ Asignación protocolo → sitio/activo con frecuencia
✅ Generación manual de inspecciones
✅ Ejecución del checklist con foto y firma
✅ Creación automática de casos por criterios fallidos
✅ Bitácora de casos con cambios de estado
✅ Dashboard supervisor
✅ Exportación PDF de inspección
✅ Configuración de etiquetas por organización
✅ Roles: admin / supervisor / tecnico / auditor

🔜 v2 — Scheduler automático por frecuencia
🔜 v2 — Notificaciones email / WhatsApp
🔜 v2 — Score ponderado por peso de criterios
🔜 v2 — Mapa de sitios con geolocalización
🔜 v2 — App mobile nativa
🔜 v2 — API pública REST
```

---

## 🌐 Infraestructura de deploy

```
Cloudflare DNS
    └── audita.nirv.app → IP del VPS

VPS Hetzner CX32 (4 vCPU, 8 GB RAM, ~€8.5/mes)
    └── Coolify
          ├── audita-backend   (Spring Boot container)
          ├── audita-frontend  (Angular/Nginx container)
          └── Redis            (cache y sesiones)

Servicios externos:
    ├── Supabase          (PostgreSQL managed)
    ├── Cloudflare R2     (storage fotos/PDFs)
    └── Resend / SES      (emails transaccionales)
```

**SSL automático** via Coolify + Let's Encrypt.

---

## 💰 Costo mensual estimado

| Servicio            | Costo        |
|---------------------|--------------|
| VPS Hetzner CX32    | ~€8.5/mes    |
| nirv.app dominio    | ~$1.18/mes   |
| Supabase            | $0 free tier |
| Cloudflare R2       | $0 free tier |
| **Total**           | **~$12/mes** |

---

## 🧠 Contexto del proyecto

- **Producto:** Audita — `audita.nirv.app`
- **Ecosistema:** nirv.app (marca paraguas de productos indie)
- **Inspiración NERV/Evangelion:** nirv deriva de NERV
- **Otros productos del ecosistema:** formyx.nirv.app, scanear.nirv.app, docuconvert.nirv.app
- **Objetivo:** primer ingreso como micro-SaaS para mercado LATAM
- **Stack principal del dev:** Java/Spring Boot, Angular, PostgreSQL

---

*audita.nirv.app — nirv.app ecosystem*
