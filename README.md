<div align="center">

<img src="docs/readme/banner.svg" alt="Odessa Oil — Inspección, certificación y trazabilidad de equipos a presión" width="100%">

<br/>

**Cada equipo a presión con su estado real, su vencimiento y su recorrido por el taller, sin planillas sueltas.**

<br/>

<img alt="En producción: sistema.odessaoil.com" src="https://img.shields.io/badge/EN_PRODUCCI%C3%93N-sistema.odessaoil.com-c0263f?style=for-the-badge&labelColor=1b2340">
<img alt="Último commit: 6 de noviembre de 2026" src="https://img.shields.io/badge/%C3%BAltimo_commit-2026--11--06-4073e9?style=for-the-badge&labelColor=1b2340">
<img alt="Licencia propietaria" src="https://img.shields.io/badge/licencia-propietaria-ededed?style=for-the-badge&labelColor=1b2340">

<br/><br/>

<img alt="Laravel 13" src="https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white">
<img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=flat-square&logo=php&logoColor=white">
<img alt="React 19" src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white">
<img alt="Inertia 3" src="https://img.shields.io/badge/Inertia-3-9553E9?style=flat-square&logo=inertia&logoColor=white">
<img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7_estricto-3178c6?style=flat-square&logo=typescript&logoColor=white">
<img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white">
<img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-646cff?style=flat-square&logo=vite&logoColor=white">
<img alt="MySQL / MariaDB" src="https://img.shields.io/badge/MySQL_%2F_MariaDB-8%2B-4479A1?style=flat-square&logo=mysql&logoColor=white">
<img alt="PHPUnit 12" src="https://img.shields.io/badge/PHPUnit-12-3c9cd7?style=flat-square">

</div>

<img src="docs/readme/divider.svg" alt="" width="100%">

## <img src="docs/readme/ic-indice.svg" width="24" height="24" alt=""> Contenido

- [El problema](#-el-problema)
- [La solución](#-la-solución)
- [Funcionalidades](#-funcionalidades)
- [Arquitectura](#-arquitectura)
- [Flujos de trabajo](#-flujos-de-trabajo)
- [Modelo de datos](#-modelo-de-datos)
- [Criterios y decisiones](#-criterios-y-decisiones)
- [Stack](#-stack)
- [Estructura del repo](#-estructura-del-repo)
- [Puesta en marcha](#-puesta-en-marcha)
- [Pruebas y calidad](#-pruebas-y-calidad)
- [Despliegue](#-despliegue)
- [Estado y pendientes](#-estado-y-pendientes)
- [Licencia y autoría](#-licencia-y-autoría)

## <img src="docs/readme/ic-problema.svg" width="24" height="24" alt=""> El problema

Odessa Oil inspecciona, repara y certifica equipos a presión de sus clientes. Cada pieza tiene una o varias certificaciones (COS, COC…) que vencen, y un equipo que sale a operar con una certificación vencida es un riesgo y un incumplimiento. Antes de este sistema, la información vivía en una plataforma anterior (auditada en [`docs/auditoria-sistema-actual.md`](docs/auditoria-sistema-actual.md)) con problemas concretos:

- **El estado de un equipo no se podía confiar.** Se veía como un ícono de color, sin texto, y no había forma de saber qué informe lo había fijado.
- **Saber si un equipo armado podía salir** obligaba a abrir el set y revisar sus piezas una por una.
- **El taller trabajaba con banderas** («liberado», «despachado») que no decían quién ni cuándo, y «en taller» y «despachados» eran pantallas separadas.
- **Identificadores secuenciales en la URL** (`/view/526`, `/download/8498`): cambiando el número se podía recorrer el inventario y los documentos.
- **Nadie avisaba a tiempo.** El cliente tenía que adivinar cuándo mandar un equipo al taller para que no perdiera la certificación mientras lo reparaban.

El detalle, punto por punto y con la solución aplicada, está en [`docs/problemas-y-oportunidades.md`](docs/problemas-y-oportunidades.md).

## <img src="docs/readme/ic-solucion.svg" width="24" height="24" alt=""> La solución

Una plataforma web multiempresa que registra el **inventario de cada cliente**, sus **informes de inspección** y vencimientos, y el **recorrido del equipo por el taller**, con aislamiento estricto entre organizaciones y auditoría de cada cambio.

- **El estado de un equipo se deriva, nunca se asigna a mano**: sale de sus informes finales.
- **Cada equipo tiene una fecha «mandar antes de»** calculada con los días de taller de cada servicio, para que llegue y vuelva sin perder la certificación.
- **El cliente ve lo suyo, en tiempo real**, y decide si autoriza una reparación (que se le cobra).

| Rol | Alcance |
|---|---|
| Superadministrador | Todo el sistema. |
| Taller | Inventario, informes, recepciones y envíos de todas las empresas. |
| Cliente · Operador | Lo propio: consulta, carga de envíos, decisión sobre reparaciones y certificaciones de otra empresa. |
| Cliente · Consulta | Lo propio, solo lectura. |

El detalle está en la [matriz de roles y permisos](docs/matriz-roles-permisos.md), que se genera desde `Permissions::roleMatrix()`.

## <img src="docs/readme/ic-funcionalidades.svg" width="24" height="24" alt=""> Funcionalidades

<table>
<tr>
<td width="50%" valign="top">

### Inventario

- Piezas, equipos genéricos y **sets** (equipos armados con varias piezas), con buscador predictivo por serie, código o referencia del cliente.
- Ficha del equipo con **bitácora de inspecciones**, documentos privados, comentarios y trazabilidad completa.
- **Certificación de otra empresa** cargada a mano en la ficha, cuando Odessa no tiene un dictamen propio de esa operación.
- Catálogo de productos: el maestro del que cuelgan las series de todos los equipos.
- Exportación a Excel de activos y vencimientos.

</td>
<td width="50%" valign="top">

### Informes de inspección

- Informe con una **línea de dictamen por pieza y servicio** (resultado, vencimiento y precinto).
- Borrador oculto al cliente; **solo el informe final** fija estado y vencimiento.
- Edición y baja de informes finales con motivo, recálculo y auditoría.
- Búsqueda por número de informe, serie, referencia del cliente o código de cualquiera de sus equipos.

</td>
</tr>
<tr>
<td valign="top">

### Taller

- **Envíos del cliente**: borrador, envío y recepción por el taller pieza por pieza (con recepción parcial y aviso de lo que no llegó).
- Ingreso directo al taller sin envío previo.
- Etapas: pendiente, en proceso, aprobado, rechazado, en consulta con el cliente, sin solución, cancelado y despachado.
- Un equipo **en circuito no se puede volver a enviar** hasta que se despacha.
- «Deshacer» un dictamen (solo superadministrador).

</td>
<td valign="top">

### Reportes, avisos y administración

- Panel con indicadores y reportes por empresa (status, vencimientos y trabajos) en pantalla y Excel.
- **Avisos de recertificación** por correo según la fecha límite de envío, y campana de notificaciones.
- Sitio público, solicitud de acceso y resumen de solicitudes pendientes dos veces por día.
- Usuarios con permisos adicionales, organizaciones con sus operaciones habilitadas, operaciones con sus días de taller y registro de auditoría.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" alt="" width="100%">

## <img src="docs/readme/ic-arquitectura.svg" width="24" height="24" alt=""> Arquitectura

<p align="center">
  <img src="docs/readme/flujo.svg" alt="Cómo funciona: el cliente declara un envío, el taller lo recibe, inspecciona y repara, el informe final dicta por pieza, la aptitud se recalcula sola y el cliente recibe el aviso antes de que venza" width="100%">
</p>

**Monolito con Inertia**: Laravel resuelve rutas, permisos y reglas; React solo pinta lo que recibe. No hay API intermedia porque no existe aplicación móvil ni integración externa ([D1](docs/decisiones-tecnicas.md)).

```mermaid
flowchart LR
    staff(["Personal de Odessa<br/>superadmin · taller"]) -->|HTTPS| panel
    client(["Cliente<br/>operador · consulta"]) -->|HTTPS| panel
    panel["Panel web<br/>React 19 · Inertia 3"] -->|Inertia| app["Laravel 13<br/>permisos + Policies<br/>alcance por empresa"]
    app --> actions["Actions del negocio<br/>envío · taller · informe"]
    actions -->|al finalizar| status["RecalculateAssetStatus<br/>estado derivado"]
    status --> db[("MySQL / MariaDB")]
    app -->|Eloquent| db
    app -->|descarga autorizada| files[("Disco privado<br/>certificados · fotos · remitos")]
    app -->|avisos por correo| queue["Cola de trabajos<br/>tabla jobs"]
    queue -->|SMTP| mail["Servidor de correo"]
    cron(["Cron del hosting"]) -->|"GET /cron cada minuto"| sched["Scheduler<br/>schedule:run"]
    sched -->|queue:work| queue

    classDef brand fill:#4073e9,stroke:#1b2340,color:#fff
    classDef crimson fill:#c0263f,stroke:#1b2340,color:#fff
    classDef navy fill:#1b2340,stroke:#0b1020,color:#fff
    class panel,app,actions brand
    class status crimson
    class db,files,queue navy
```

| Capa | Cómo está resuelta |
|---|---|
| Rutas y permisos | El middleware `permission:` es la primera barrera y las Policies la segunda. |
| Negocio | Actions invocables (`AuthorizeShipment`, `ChangeReceptionStage`, `FinalizeInspectionReport`, `RecalculateAssetStatus`…), una por caso de uso. Sin servicios genéricos ni repositorios. |
| Datos | Eloquent con un scope global por organización; lo ajeno responde 404. |
| Interfaz | Inertia + React 19 con TypeScript estricto; las reglas viven en PHP y React recibe datos ya resueltos. |
| Tareas programadas | El hosting no tiene cron de consola: una ruta `/cron` protegida dispara `schedule:run`, que vacía la cola de correos cada minuto. |

## <img src="docs/readme/ic-flujos.svg" width="24" height="24" alt=""> Flujos de trabajo

### Del envío del cliente al despacho

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente operador
    participant S as Sistema
    participant T as Taller
    C->>S: arma el envío y declara los equipos
    S-->>C: rechaza un equipo que ya está en circuito
    C->>S: envía (pendiente de recepción)
    T->>S: da recepción pieza por pieza
    Note over S: una recepción por equipo,<br/>lo que no llegó queda marcado
    T->>S: empieza el trabajo e inspecciona
    alt Aprobado
        T->>S: finaliza el informe con el dictamen
        S->>S: RecalculateAssetStatus fija estado y vencimiento
    else Rechazado
        S-->>C: consulta por correo: ¿autoriza reparar?
        C->>S: SÍ (se re-trabaja) o NO (vuelve sin reparar)
    end
    T->>S: despacha
    S-->>C: el equipo vuelve a estar disponible para enviar
```

### Etapas de una recepción en el taller

```mermaid
stateDiagram-v2
    state "Pendiente" as pending
    state "En proceso" as inProgress
    state "Aprobado" as approved
    state "Despachado" as dispatched
    state "Rechazado" as rejected
    state "En consulta con el cliente" as awaiting
    state "Sin solución" as unrepairable
    state "No autorizada" as declined
    state "Devuelto sin reparar" as returned
    state "Cancelada, a devolver" as cancelled
    state "Devuelta sin trabajar" as returnedCancelled
    state "Eliminada (baja lógica)" as deleted

    [*] --> pending
    pending --> inProgress: empezar
    inProgress --> approved: aprobar
    approved --> dispatched: despachar
    approved --> inProgress: deshacer (superadmin)
    inProgress --> rejected: rechazar
    rejected --> awaiting: consultar
    awaiting --> pending: SÍ, se re-trabaja
    awaiting --> declined: NO
    rejected --> unrepairable: motivo obligatorio
    declined --> returned
    unrepairable --> returned
    pending --> cancelled: cancelar
    inProgress --> cancelled: cancelar
    rejected --> cancelled: cancelar
    awaiting --> cancelled: cancelar
    cancelled --> returnedCancelled: despachar
    pending --> deleted: eliminar repetida
    dispatched --> [*]
    returned --> [*]
    returnedCancelled --> [*]
```

Ninguna etapa es una columna: todas se derivan de los hitos registrados (quién y cuándo) en `Reception::stage()`. Cancelar no recalcula la aptitud; un equipo devuelto sin reparar queda **No apto y sin vencimiento**.

### Estado de un equipo

```mermaid
stateDiagram-v2
    state "Sin inspección" as unknown
    state "Apto" as fit
    state "Por vencer (60 días o menos)" as expiring
    state "No apto" as unfit

    [*] --> unknown
    unknown --> fit: primer informe final Apto
    unknown --> unfit: informe final No Apto
    fit --> expiring: se acerca el vencimiento
    expiring --> fit: recertificado
    expiring --> unfit: venció
    fit --> unfit: dictamen No Apto
    unfit --> fit: nuevo informe Apto
```

La regla completa está en [`docs/flujos-de-negocio.md`](docs/flujos-de-negocio.md#3-cómo-se-determina-la-aptitud): solo cuentan los informes **finales**; los servicios operativos («No Aplica») no cambian el estado; gana el dictamen más reciente. Un informe pasa por borrador (oculto al cliente), preliminar opcional y final; un final se puede anular o eliminar con motivo, y siempre queda en la auditoría.

## <img src="docs/readme/ic-datos.svg" width="24" height="24" alt=""> Modelo de datos

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : "tiene"
    ORGANIZATIONS ||--o{ ASSETS : "posee"
    ORGANIZATIONS }o--o{ SERVICES : "operaciones habilitadas"
    ORGANIZATIONS ||--o{ SHIPMENTS : "envía"
    ORGANIZATIONS ||--o{ INSPECTION_REPORTS : "recibe"
    MANUFACTURERS ||--o{ CATALOG_ITEMS : "fabrica"
    CATALOG_ITEMS ||--o{ ASSETS : "modelo de"
    ASSETS ||--o{ ASSETS : "set con piezas"
    ASSETS ||--o{ INSPECTION_REPORT_ASSET : "inspeccionado en"
    INSPECTION_REPORTS ||--o{ INSPECTION_REPORT_ASSET : "dictamina"
    SERVICES ||--o{ INSPECTION_REPORT_ASSET : "ejecutado"
    ASSETS ||--o{ ASSET_EXTERNAL_CERTIFICATIONS : "certificado por otra empresa"
    SHIPMENTS ||--o{ SHIPMENT_ITEMS : "declara"
    ASSETS ||--o{ SHIPMENT_ITEMS : "viaja en"
    SHIPMENT_ITEMS |o--o| RECEPTIONS : "se recibe como"
    ASSETS ||--o{ RECEPTIONS : "ingresa al taller"
    INSPECTION_REPORTS |o--o{ RECEPTIONS : "resuelve"
    USERS ||--o{ ACTIVITY_LOGS : "produce"

    ORGANIZATIONS {
        uuid public_id
        string name
        string short_code
        boolean is_active
    }
    SERVICES {
        string code
        string name
        boolean determines_fitness
        int validity_days
        int turnaround_days
    }
    ASSETS {
        uuid public_id
        string kind
        string serial_number
        string code
        string client_reference
        boolean is_set
        string status
        date expires_at
        date send_by_at
    }
    INSPECTION_REPORTS {
        uuid public_id
        string number
        string status
        date inspected_at
        timestamp finalized_at
    }
    INSPECTION_REPORT_ASSET {
        string result
        date expires_at
        string seal
        text findings
    }
    SHIPMENTS {
        uuid public_id
        string reference
        string status
        timestamp submitted_at
    }
    RECEPTIONS {
        uuid public_id
        date received_at
        date promised_at
        timestamp released_at
        timestamp dispatched_at
        timestamp cancelled_at
    }
    ACTIVITY_LOGS {
        string action
        json changes
        string ip_address
    }
```

Además: documentos polimórficos en disco privado (`documents`), comentarios, notificaciones, alertas de recertificación, solicitudes de acceso y las tablas de permisos de `spatie/laravel-permission`. El detalle de cada entidad está en [`docs/modelo-de-datos.md`](docs/modelo-de-datos.md).

<img src="docs/readme/divider.svg" alt="" width="100%">

## <img src="docs/readme/ic-criterios.svg" width="24" height="24" alt=""> Criterios y decisiones

| Decisión | Por qué |
|---|---|
| Monolito con Inertia, sin API REST | La autorización vive en un solo lugar y no hay contratos que versionar; no existe app móvil ni integración externa. |
| Estado de aptitud **derivado y desnormalizado** en `assets` | Filtrar y ordenar cientos de piezas por estado sin subconsulta por fila. La fuente de verdad sigue siendo `inspection_report_asset` y una Action idempotente lo reconstruye. |
| Piezas y genéricos en **una sola tabla** | Comparten ciclo de inspección, bitácora y estado; separarlos duplicaba consultas, Policies y pantallas. |
| `determines_fitness` en el servicio | Qué servicios certifican y cuáles son operativos es un dato, no un `if`: sumar un servicio certificante es un registro, no un despliegue. |
| Hitos del taller como **marcas de tiempo** | `released_at`/`dispatched_at` con su responsable dicen quién y cuándo, no solo «sí». |
| **UUID v7** en las rutas | Nadie puede enumerar el inventario ni los documentos; v7 es ordenable por tiempo y mantiene los índices compactos. |
| Aislamiento por **scope global + Policy** | Redundante a propósito: si alguien quita el scope, la Policy sigue cortando. Lo ajeno responde 404, no 403, para no confirmar que existe. |
| El precinto vive en la línea del informe | Cambia con cada inspección; un precinto histórico no se pierde. |
| PHP 8.3 como piso | Es la versión de consola del servidor; `config.platform.php` está fijado para que `composer install` resuelva dependencias compatibles. |

### Reglas de negocio que no se ven a simple vista

- **«Mandar antes de»**: por cada certificación apta, su vencimiento menos los días de taller de **su** servicio (si no tiene, los del tipo de catálogo; si no, 30) y un margen de 15 días. El equipo toma la fecha **más próxima**, aunque no sea la de la certificación que vence primero. Un set también se acota por las fechas de sus piezas. Un solo lugar lo decide: `RecertificationWindow::turnaround()`.
- **La reparación la decide el cliente** (se le cobra) y se intenta una sola vez. «Sin solución» lo decide el taller, con motivo obligatorio.
- **Una certificación de otra empresa** solo cuenta donde Odessa no tiene un dictamen final de esa operación; si lo tiene, rige su informe.
- **Un equipo en circuito no se reenvía**: tiene una recepción sin despachar o figura en un envío sin recibir.

### Seguridad

- Permisos y Policies sobre cada acción, más aislamiento por organización en el modelo: un cliente solo alcanza lo suyo aunque adivine un identificador.
- Documentos fuera de `public/`, con descarga autorizada, enlace que vence y auditoría de cada descarga.
- Sesiones y cookies endurecidas, CSRF, límite de intentos de acceso, CSP con nonce, HSTS y anti-framing.
- Formulario público con honeypot y límite de 5 solicitudes por hora e IP; nunca pide contraseña.
- La auditoría filtra contraseñas, tokens y secretos. El repositorio no contiene `.env`, datos de clientes, respaldos ni logs: **no fuerce la inclusión** de `.env`, `storage/` ni `dist/`.

## <img src="docs/readme/ic-stack.svg" width="24" height="24" alt=""> Stack

| Capa | Tecnología | Versión |
|---|---|---|
| Backend | PHP · Laravel | ^8.3 (piso del servidor) · 13.29 |
| Puente | Inertia (Laravel / React) | 3.3 / 3.6 |
| Interfaz | React · TypeScript (estricto) | 19.2 · 7.0 |
| Estilos y build | Tailwind CSS · Vite | 4.3 · 8.2 |
| Componentes | Radix UI · TanStack Table · lucide-react · Sonner | primitivas accesibles · 8.21 · 1.x · 2.x |
| Formularios | react-hook-form · Zod | 7.x · 4.4 |
| Gráficos y movimiento | Apache ECharts (registro selectivo) · Motion | 6.1 · 12.43 |
| Subida de archivos | Uppy | 5.2 |
| Permisos | spatie/laravel-permission | 8.3 |
| Planillas Excel | openspout/openspout | 4.32 |
| Datos | MySQL en desarrollo · MariaDB en producción | 8+ |
| Calidad | PHPUnit · Laravel Pint · `tsc --noEmit` | 12.5 · 1.30 |

<sub>Versiones de `composer.lock` y `package-lock.json`.</sub>

## <img src="docs/readme/ic-estructura.svg" width="24" height="24" alt=""> Estructura del repo

```text
app/Actions/          casos de uso: envío, recepción, informe, recálculo de aptitud e importación
app/Console/Commands/ avisos de recertificación, resumen de solicitudes, recálculo de fechas, carga y reinicio
app/Http/             controladores (Admin, Workshop, Auth), validaciones y middleware de seguridad
app/Models/           modelos de dominio; junto a Policies/, Enums/ y Notifications/
app/Support/          permisos, auditoría, planillas, ventana de recertificación y resumen de certificaciones
resources/js/         Inertia + React (pages/, components/, layouts/)
database/             27 migraciones y seeders (roles, catálogo y datos de ejemplo)
tests/Feature/        pruebas de comportamiento
deploy/               empaquetado de producción y notas del servidor
docs/                 documentación funcional, técnica y manuales
```

### Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/arquitectura-tecnica.md) · [Decisiones técnicas](docs/decisiones-tecnicas.md) | Organización del código, flujo de una petición, rendimiento y alternativas descartadas |
| [Modelo de datos](docs/modelo-de-datos.md) · [Flujos de negocio](docs/flujos-de-negocio.md) | Entidades, aptitud, pipeline del taller y aislamiento |
| [Matriz de roles y permisos](docs/matriz-roles-permisos.md) · [Criterios de aceptación](docs/criterios-de-aceptacion.md) | Quién puede qué y cómo se valida |
| [Manual de usuario](docs/manual-usuario.md) · [Manual del administrador](docs/manual-administrador.md) | Uso diario, con capturas |
| [Instalación local](docs/instalacion-local.md) · [Despliegue paso a paso](docs/DESPLIEGUE-PASO-A-PASO.md) · [Copias y restauración](docs/backup-y-restauracion.md) | Operación |
| [Auditoría del sistema anterior](docs/auditoria-sistema-actual.md) · [Problemas y oportunidades](docs/problemas-y-oportunidades.md) | De dónde salió cada decisión |

<img src="docs/readme/divider.svg" alt="" width="100%">

## <img src="docs/readme/ic-arranque.svg" width="24" height="24" alt=""> Puesta en marcha

**Requisitos:** PHP 8.3+ con `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, `xml` y `zip`; Composer 2; Node.js 20+; MySQL 8+.

```bash
git clone https://github.com/santiagoAbasto/odessa.git && cd odessa
composer install && npm install
cp .env.example .env && php artisan key:generate
```

Cree la base `odessaoil`, complete `DB_USERNAME` y `DB_PASSWORD` en `.env` y ejecute:

```bash
php artisan migrate --seed  # roles, catálogo y datos de ejemplo (usuarios *@odessaoil.test)
composer run dev            # servidor, cola, logs y Vite
```

La clave de los usuarios de ejemplo sale de `DEMO_PASSWORD`; si está vacía, se genera y se muestra una sola vez. Más detalle en la [guía de instalación local](docs/instalacion-local.md).

### Variables de entorno

Todas están en [`.env.example`](.env.example), sin valores reales.

| Grupo | Variables |
|---|---|
| Aplicación | `APP_URL`, `APP_TIMEZONE`, `APP_LOCALE` |
| Base de datos | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` |
| Sesión y cola | `SESSION_*`, `QUEUE_CONNECTION`, `CACHE_STORE` |
| Correo | `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_*`, `ODESSA_MAIL_COPY_TO` |
| Reglas del negocio | `ODESSA_EXPIRY_WARNING_DAYS` (60), `ODESSA_DEFAULT_VALIDITY_DAYS` (365), `ODESSA_TURNAROUND_DAYS` (30), `ODESSA_SAFETY_MARGIN_DAYS` (15) |
| Avisos de recertificación | `ODESSA_RECERT_NOTICE_DAYS`, `ODESSA_RECERT_DIGEST_DAY`, `ODESSA_RECERT_COPY_TO` |
| Documentos | `ODESSA_DOCUMENTS_DISK`, `ODESSA_UPLOAD_MAX_KB`, `ODESSA_DOWNLOAD_TTL` |
| Cron por HTTP | `ODESSA_CRON_USER`, `ODESSA_CRON_PASSWORD` (en `config/odessa.php`) |
| Datos de ejemplo | `DEMO_PASSWORD` |

### Comandos propios

| Comando | Para qué |
|---|---|
| `php artisan odessa:avisar-recertificacion` | Avisos por correo de equipos que deben mandarse al taller (programado a las 07:00) |
| `php artisan odessa:resumen-solicitudes` | Resumen de solicitudes de acceso pendientes (programado a las 8 y a las 16) |
| `php artisan odessa:recalcular-fechas-envio [--servicio=COS]` | Rehace la fecha «mandar antes de» guardada |
| `php artisan odessa:cargar-produccion` | Carga del inventario inicial del cliente |
| `php artisan odessa:reiniciar-a-inicial` | Vacía las pruebas de una base **nombrada** y recarga el inventario; sin `--confirmar` es una corrida de prueba |
| `php artisan app:production-check` | Comprobación previa a producción |

## <img src="docs/readme/ic-pruebas.svg" width="24" height="24" alt=""> Pruebas y calidad

```bash
php artisan test            # suite completa (incluye un recorrido de todas las pantallas con 4 roles)
npm run types               # TypeScript estricto
npm run build               # build de producción
./vendor/bin/pint --test    # estilo de código
```

`tests/Feature/` tiene 56 archivos de pruebas de comportamiento (aislamiento entre empresas, flujo del taller, aptitud, envíos, informes, seguridad de documentos, avisos, reinicio a inicial…). Las pruebas usan **SQLite en memoria**: no tocan ninguna base real. Para este README no se volvió a correr la suite.

## <img src="docs/readme/ic-despliegue.svg" width="24" height="24" alt=""> Despliegue

Producción corre en un hosting administrado (Apache + PHP-FPM y MariaDB), sin Docker. Cada versión se publica así:

1. `bash deploy/empaquetar.sh` valida `composer.json`, corre los tipos, compila el frontend y arma un ZIP con **lista blanca**: nunca incluye `.env`, documentos, pruebas, logs ni `storage/`.
2. Respaldo de la base de producción antes de tocar nada.
3. Subida del paquete, verificación del `sha256` y descompresión sobre la aplicación.
4. `php artisan migrate --force` (migraciones aditivas) y, si hay permisos nuevos, `php artisan db:seed --class=RolePermissionSeeder --force`.
5. `route:clear`, `view:clear` y vaciado del OPcache. La configuración **no se cachea** en ese servidor.

Las notificaciones por correo se encolan: producción necesita que se ejecute `php artisan schedule:run` cada minuto (allí, por la ruta `/cron`). Rollback: volver al paquete anterior; las migraciones son aditivas. La guía completa, con verificación y vuelta atrás, está en [Despliegue paso a paso](docs/DESPLIEGUE-PASO-A-PASO.md); las copias de seguridad, en [Copias y restauración](docs/backup-y-restauracion.md).

<img src="docs/readme/divider.svg" alt="" width="100%">

## <img src="docs/readme/ic-estado.svg" width="24" height="24" alt=""> Estado y pendientes

- **En producción** en `sistema.odessaoil.com` al menos desde octubre de 2026 (las notas del servidor registran el cron y el correo desde el 08/10/2026), con entregas por lotes desde la versión 1.0 del 1 de septiembre de 2026 y el inventario inicial del cliente cargado el 30/10/2026.
- **Último commit:** 6 de noviembre de 2026 (`e6ab2d3`), el comando `odessa:reiniciar-a-inicial` para dejar producción como el día de la puesta en marcha.
- Lotes recientes: restablecer acceso por correo, informes editables, sets y buscadores (04/11); «mandar antes de» por servicio (04/11); sin reenvío de equipos en circuito, cancelar en taller, filtros de informes y certificación de otra empresa (05/11).

Pendientes documentados:

- Registrar la inspección al aprobar una recepción («bitácora antes de aprobar»), con el diseño todavía por confirmar.
- Decidir si el taller también puede cargar certificaciones de otra empresa (hoy solo Cliente · Operador y superadministrador).

<sub>El estado de producción sale del historial de git y de las notas del proyecto; no se comprobó en el servidor para este README.</sub>

## <img src="docs/readme/ic-licencia.svg" width="24" height="24" alt=""> Licencia y autoría

Software propietario de Odessa Oil. No se autoriza su uso, copia ni distribución sin permiso.

Desarrollado por **Ing. Santiago Abasto**.
