# Documento de Arquitectura de Software (SAD) — Sistema-Previsional-SF1

## 1. Propósito y Alcance Arquitectónico

Este documento describe la arquitectura de software de **Sistema-Previsional-SF1**, utilizando el enfoque del **Modelo C4**  junto con los **Registros de Decisiones de Arquitectura (ADR)** fundamentales del proyecto.

La arquitectura toma como línea base:
- [Contexto y alcance del proyecto](contexto_y_alcance_del_proyecto.md): subsistemas de recaudación y cuotas, valorización diaria NYSE y límites regulatorios, expedientes/prestaciones CPP y motor actuarial/liquidación bajo regímenes mutuamente excluyentes (**CCI** y **CPP**).
- [SRS, Historias de Usuario y Casos de Uso](srs_hu_y_cu.md): requisitos funcionales (`RF-01` a `RF-20`), no funcionales (`RNF-01` a `RNF-05`) y casos de uso (`UC-01` a `UC-21`).
- [Modelo Entidad-Relación (MER)](modelo_entidad_relaci_n_mer.md): esquema relacional de 33 entidades en `snake_case`, con bitácora inmutable `registro_sistema` y precisión de 6 decimales para cuotas.

### Requisitos No Funcionales Rectores

| Código | Restricción / Calidad | Impacto Arquitectónico |
| :--- | :--- | :--- |
| `RNF-01` | Precisión a 6 decimales en valor cuota y saldos de cuotas | Uso estricto de tipos de punto fijo (`BigDecimal` en backend y `NUMERIC` en PostgreSQL). |
| `RNF-02` | Uso obligatorio de tablas biométricas oficiales y tasas técnicas | Motor actuarial desacoplado que consulta `tabla_biometrica` y `tasa_descuento_tecnico` vigentes. |
| `RNF-03` | Auditoría trazable e inmutable de operaciones | Servicio transversal de auditoría con escritura *append-only* sobre `registro_sistema`. |
| `RNF-04` | Estructura dividida en capas para facilitar mantenimiento | Arquitectura en capas dentro del backend Java + Spring Boot. |
| `RNF-05` | Modelo RBAC0 para integridad y seguridad | Control de acceso por roles fijos, verificación de `usuario.estado` y aislamiento de contexto en backend. |

---

## 2. Explicacion por Niveles

### 2.1 Nivel 1: Diagrama de Contexto del Sistema

De forma general, **Sistema-Previsional-SF1** actúa como la plataforma central que conecta a los participantes externos (afiliados y empleadores) y a los operadores internos de la administradora previsional con las referencias regulatorias y bursátiles necesarias para operar los regímenes **CCI** y **CPP**.

- **Afiliados (CCI / CPP) y Trabajadores Independientes:** Consultan saldos en cuotas, solicitan traspasos entre multifondos CCI, registran aportes voluntarios/independientes, declaran derechohabientes y consultan proyecciones de pensión.
- **Empleadores:** Envían planillas de cotización de trabajadores dependientes y reciben alertas de mora o rezagos.
- **Operadores Internos de la Administradora:** Agrupa los roles operativos definidos en el SRS (*Gestor de Recaudación y Cobranza*, *Analista de Operaciones*, *Gestor de Fondos CPP*, *Gestor de Inversiones / Cumplimiento*, *Gestor de Beneficios y Pagos* y *Auditor / Administrador*).
- **Sistemas y Referencias Externas:**
  - **Calendario y Cierre Bursátil (NYSE):** Referencia diaria de cierre para calcular el valor cuota CCI y determinar el 4.º día hábil bursátil de traspasos.
  - **Normativa Oficial y Tablas Biométricas:** Fuente oficial de tablas de mortalidad por edad/sexo, tasas técnicas, parámetros de deducción y límites regulatorios.
  - **Servicio de Notificaciones:** Canal saliente para envío de alertas previsionales de mora y rezagos.

```mermaid
flowchart TB
    afiliado["Afiliado CCI / CPP e Independiente\n(Consulta cuotas, aporta, traspasa, simula pension)"]
    empleador["Empleador\n(Envia planillas de cotizacion y recibe alertas)"]
    operadores["Operadores Internos\n(Recaudacion, Operaciones, Fondos CPP, Cumplimiento, Beneficios, Auditoria)"]

    sistema[["Sistema-Previsional-SF1\n(Plataforma integral de gestion previsional CCI y CPP)"]]

    nyse["Mercado / Calendario NYSE\n(Cierre diario y dias habiles bursatiles)"]
    normativa["Fuentes Normativas y Actuariales\n(Tablas biometricas, tasas tecnicas y limites)"]
    notificaciones["Canal de Notificaciones\n(Alertas de mora y rezagos)"]

    afiliado -->|"Gestiona aportes, traspasos CCI, derechohabientes y consultas"| sistema
    empleador -->|"Carga planillas y regulariza cotizaciones"| sistema
    operadores -->|"Administra cobranza, fondos, expedientes, liquidaciones y auditoria"| sistema

    sistema -->|"Sincroniza cierre diario y calendario habil"| nyse
    sistema -->|"Aplica tablas biometricas y limites regulatorios"| normativa
    sistema -->|"Envia alertas de mora y rezagos"| notificaciones
```

---

### 2.2 Nivel 2: Diagrama de Contenedores

En un nivel intermedio de abstracción, el sistema se compone de tres contenedores principales bajo control del proyecto y sus integraciones externas:

1. **Portal Web Previsional (Frontend SPA):** Aplicación web ejecutada en el navegador del usuario. Adapta vistas y flujos según el contexto (`CCI`, `CPP`, `EMPLEADOR` u operación interna) y se comunica exclusivamente con el backend mediante HTTPS/JSON.
2. **Backend Core Previsional (Java + Spring Boot):** Contenedor central que expone la API REST, aplica la autenticación y autorización **RBAC0**, ejecuta toda la lógica de negocio previsional y actuarial, y programa procesos automáticos (*jobs* de cierre NYSE, liquidación de traspasos al 4.º día hábil, detección de mora y liquidación mensual).
3. **Infraestructura de Datos y Plataforma (Supabase):** Provee la base de datos relacional **PostgreSQL** gestionada (donde residen las 33 entidades del MER, incluida la bitácora *append-only* `registro_sistema`) y los servicios de almacenamiento de respaldo/archivos de soporte.

```mermaid
flowchart TB
    usuarios["Usuarios Externos e Internos\n(Afiliados, Empleadores, Operadores)"]

    subgraph limite["Sistema-Previsional-SF1"]
        frontend["Portal Web Previsional\n(Frontend Web SPA)\nInterfaz por contexto CCI, CPP, Empleador y Operacion"]
        backend["Backend Core Previsional\n(Java + Spring Boot)\nAPI REST, RBAC0, Reglas de Negocio, Motor Actuarial y Batch"]
        supabase["Infraestructura Supabase\n(PostgreSQL gestionado + Storage)\n33 entidades del MER y auditoria inmutable"]
    end

    nyse["Calendario y Cierre NYSE\n(Referencia bursatil)"]
    notificaciones["Servicio de Notificaciones\n(Correo / Alertas)"]

    usuarios -->|"HTTPS"| frontend
    frontend -->|"API REST JSON + Token / Sesion"| backend
    backend -->|"JDBC / Pool de Conexiones SQL"| supabase
    backend -->|"Consulta calendario y precios de cierre"| nyse
    backend -->|"Despacha alertas de mora y rezagos"| notificaciones
```

---

### 2.3 Nivel 3: Diagrama de Componentes (Backend Core Previsional)

El contenedor **Backend Core Previsional** sigue una **arquitectura en capas** (`RNF-04`) que separa la exposición HTTP y la seguridad, la orquestación de casos de uso y procesos automáticos, las reglas puras del dominio previsional y el acceso a datos en PostgreSQL (Supabase):

- **Capa de Presentación y Seguridad:**
  - *Controladores REST por Módulo:* Exponen los endpoints agrupados según los 4 módulos del SRS.
  - *Filtro de Sesión y Seguridad RBAC0:* Verifica identidad, vigencia del sujeto (`usuario.estado`), rol fijo (`RBAC0`) y exclusividad de contexto (`CCI`, `CPP`, `EMPLEADOR`).
- **Capa de Aplicación / Negocio:**
  - *Gestión de Acceso, Cuentas y Auditoría:* Registro, login/logout y registro inmutable en `registro_sistema`.
  - *Recaudación, Mora, Rezagos y Cobranza:* Validación de planillas, cálculo de comisiones/seguros, conciliación de rezagos, alertas y deuda presunta ejecutiva.
  - *Fondos, Valorización NYSE y Cumplimiento:* Conversión a cuotas (6 decimales), cierre diario NYSE, gestión del fondo único CPP, traspasos al 4.º día hábil y control de límites normativos.
  - *Beneficios, Prestaciones CPP y Motor Actuarial:* Derechohabientes, expedientes de pensión (4 causales), subsidios/préstamos CPP, proyecciones comparativas (Retiro Programado vs. Renta Vitalicia) y liquidaciones mensuales con descuentos de ley.
  - *Planificador de Tareas (Scheduler):* Ejecuta automáticamente el cierre diario NYSE, la liquidación de traspasos vencidos y procesos periódicos de mora/liquidación.
- **Capa de Dominio:** Entidades, invariantes de régimen (`CCI` vs. `CPP`), cálculos financieros de alta precisión y fórmulas actuariales.
- **Capa de Persistencia:** Repositorios encargados de leer y persistir transacciones ACID sobre **Supabase (PostgreSQL)**.

```mermaid
flowchart TB
    req["Peticiones HTTPS desde Frontend"]

    subgraph backend["Backend Core Previsional (Java + Spring Boot)"]
        subgraph capa_pres["Capa de Presentacion y Seguridad"]
            sec["Filtro de Sesion y RBAC0\n(Rol fijo, usuario.estado y contexto CCI/CPP)"]
            ctrl["Controladores REST\n(Modulos 1 a 4)"]
        end

        subgraph capa_app["Capa de Aplicacion y Procesos"]
            mod1["Servicio Acceso y Auditoria\n(UC-01 a UC-04)"]
            mod2["Servicio Recaudacion y Cobranza\n(UC-05 a UC-10, UC-21)"]
            mod3["Servicio Fondos, NYSE y Limites\n(UC-11 a UC-15)"]
            mod4["Servicio Beneficios y Motor Actuarial\n(UC-16 a UC-20)"]
            batch["Planificador Batch\n(Cierre NYSE, Traspasos 4D, Mora)"]
        end

        subgraph capa_dom["Capa de Dominio"]
            reglas["Entidades e Invariantes Previsionales\n(Reglas CCI/CPP, BigDecimal 6 dec., Formulas Actuariales)"]
        end

        subgraph capa_pers["Capa de Persistencia"]
            repo["Repositorios JPA / JDBC\n(Transacciones ACID y Append-Only Auditoria)"]
        end
    end

    db[("Supabase PostgreSQL\n(Esquema MER)")]

    req --> sec --> ctrl
    ctrl --> mod1 & mod2 & mod3 & mod4
    batch --> mod2 & mod3 & mod4
    mod1 & mod2 & mod3 & mod4 --> reglas
    mod1 & mod2 & mod3 & mod4 --> repo
    repo --> db
```

---

### 2.4 Nivel 4: Propuestas Conceptuales de Código

> **Nota de alcance:** Al encontrarse el proyecto en etapa de diseño arquitectónico previo a la codificación, los siguientes esquemas representan **propuestas conceptuales orientativas** para guiar la implementación en Java + Spring Boot.

#### Propuesta Conceptual A: Flujo en Capas con Guard RBAC0, Aislamiento de Régimen y Auditoría Transversal

Ilustra cómo un controlador delega la validación de rol y contexto antes de ejecutar una regla de negocio (por ejemplo, una operación exclusiva `CCI` o `CPP`) y garantiza el registro en `registro_sistema` (*append-only*).

```mermaid
classDiagram
    class TraspasoController {
        +solicitarTraspaso(dto) ResponseEntity
    }
    class RbacContextGuard {
        +verificarRol(usuario, rolRequerido) void
        +verificarUsuarioActivo(usuario) void
        +verificarRegimen(cuenta, regimenEsperado) void
    }
    class TraspasoService {
        +registrarYConfirmar(cuentaId, dto) TraspasoResult
        +liquidarPendientesNyse(fechaCierre) void
    }
    class AuditoriaService {
        +registrarEvento(contexto, operacion, entidad, detalle) void
    }
    class TraspasoCuotaRepository {
        +save(traspaso) TraspasoCuota
        +findPendientesLiquidacion(fecha) List
    }

    TraspasoController --> RbacContextGuard : valida RBAC0 y regimen
    TraspasoController --> TraspasoService : delega caso de uso
    TraspasoService --> TraspasoCuotaRepository : persiste en Supabase
    TraspasoService --> AuditoriaService : registra en registro_sistema
```

#### Propuesta Conceptual B: Motor Actuarial Desacoplado por Estrategia de Modalidad (`RF-14`, `RF-19`, `RNF-02`)

Propone separar el cálculo de **Retiro Programado** (con recálculo anual según saldo en cuotas y rentabilidad) del cálculo de **Renta Vitalicia** (Inmediata o Diferida) mediante el patrón *Strategy*, consumiendo obligatoriamente las tablas biométricas y tasas técnicas vigentes.

```mermaid
classDiagram
    class MotorActuarialService {
        +compararModalidades(cuentaId) ComparativaPension
        +calcularLiquidacionMensual(expedienteId, periodo) Liquidacion
    }
    class CalculoModalidadStrategy {
        <<interface>>
        +calcular(saldo, tablaBiometrica, tasaTecnica) Proyeccion
    }
    class RetiroProgramadoStrategy {
        +calcular(saldo, tablaBiometrica, tasaTecnica) Proyeccion
    }
    class RentaVitaliciaStrategy {
        +calcular(saldo, tablaBiometrica, tasaTecnica) Proyeccion
    }
    class TablaBiometricaRepository {
        +findVigente(edad, sexo, fecha) TablaBiometrica
    }
    class TasaDescuentoRepository {
        +findVigente(modalidad, fecha) TasaDescuento
    }

    MotorActuarialService --> CalculoModalidadStrategy : selecciona estrategia
    CalculoModalidadStrategy <|.. RetiroProgramadoStrategy
    CalculoModalidadStrategy <|.. RentaVitaliciaStrategy
    MotorActuarialService --> TablaBiometricaRepository : consulta RNF-02
    MotorActuarialService --> TasaDescuentoRepository : consulta tasa tecnica
```

#### Propuesta Conceptual C: Interacción Temporal de Solicitud y Proyección Actuarial

```mermaid
sequenceDiagram
    actor U as Afiliado / Gestor de Beneficios
    participant G as Guard RBAC0 (Backend)
    participant S as MotorActuarialService
    participant BD as Supabase PostgreSQL
    participant A as AuditoriaService

    U->>G: POST /api/actuarial/proyeccion
    G->>G: Valida token, rol fijo y usuario.estado = activo
    G->>S: Solicita comparativa (cuentaId)
    S->>BD: Obtiene saldo, sexo/edad, derechohabientes, tabla biometrica y tasa vigente
    BD-->>S: Datos vigentes del MER
    S->>S: Ejecuta RetiroProgramadoStrategy y RentaVitaliciaStrategy (BigDecimal)
    S->>BD: Guarda proyeccion_pension
    S->>A: Registra evento inmutable en registro_sistema
    S-->>U: Retorna comparativa Retiro Programado vs. Renta Vitalicia
```

#### Propuesta Conceptual D: Organización Sugerida de Paquetes en Spring Boot

```text
com.sf1.previsional
├── config/            # Configuracion Spring Security, RBAC0, Jackson/BigDecimal, Scheduler
├── security/          # Filtros de sesion/token, matriz rol->permisos, verificacion de contexto
├── audit/             # AuditoriaService y repositorio append-only (registro_sistema)
├── modules/
│   ├── acceso/        # Usuarios, cuentas CCI/CPP/Empleador y relacion laboral
│   ├── recaudacion/   # Planillas, aportes, deducciones, rezagos, mora, alertas y cobranza
│   ├── fondos/        # Cuotas, valorizacion NYSE, fondo unico CPP, traspasos 4D y limites
│   └── beneficios/    # Derechohabientes, expedientes, prestaciones CPP, motor actuarial y liquidaciones
└── shared/            # Excepciones de dominio, calendario habil NYSE y utilidades BigDecimal (escala 6)
```

---

## 3. Registro de Decisiones de Arquitectura (ADR)

### ADR-001: Arquitectura en Capas como Modelo Arquitectónico

- **Estado:** Aceptada
- **Decisión:** Estructurar el backend como una aplicación modular organizada en **arquitectura en capas** (`Presentación/API` → `Aplicación/Servicios` → `Dominio` → `Persistencia`), satisfaciendo `RNF-04`.
- **Por qué de esta decisión:**
  1. **Coherencia transaccional:** En el dominio previsional, operaciones como recibir un aporte, descontar comisión/seguro, convertir a cuotas y registrar auditoría requieren atomicidad ACID en una misma transacción de base de datos.
  2. **Mantenibilidad y claridad (`RNF-04`):** Separar controladores HTTP, reglas de negocio y acceso a datos permite modificar validaciones regulatorias o fórmulas actuariales sin afectar contratos de API ni consultas SQL.
  3. **Alineación con el alcance del proyecto:** Un monolito modular en capas evita la complejidad operativa de sistemas distribuidos mientras mantiene los cuatro subsistemas claramente delimitados por paquetes.
- **Trade-offs asumidos:**
  - *Riesgo de acoplamiento interno:* Si los desarrolladores omiten la disciplina de dependencias entre capas o módulos, puede derivar en acoplamiento excesivo.
  - *Escalado unitario:* Todo el backend escala como un único artefacto desplegable; no permite escalar de forma independiente un submódulo específico (p. ej., solo el motor actuarial) sin extraerlo posteriormente.
- **Alternativas tentativas:**
  - *Arquitectura Hexagonal (Puertos y Adaptadores):* Ofrece mayor aislamiento frente a frameworks externos, pero introduce mayor cantidad de interfaces, adaptadores y mapeos que encarecen la etapa inicial.
  - *Microservicios por subsistema:* Permitiría despliegue y escalado independiente por dominio, pero añade latencia de red, consistencia eventual (Sagas) en flujos contables y mayor costo de infraestructura y observabilidad.

---

### ADR-002: Java + Spring Boot para las Reglas de Negocio

- **Estado:** Aceptada
- **Decisión:** Implementar el núcleo de reglas de negocio, seguridad, procesos programados y API REST utilizando **Java** con el framework **Spring Boot**.
- **Por qué de esta decisión:**
  1. **Precisión numérica y tipado estático (`RNF-01`, `RNF-02`):** Java provee aritmética de punto fijo exacta mediante `BigDecimal` (esencial para 6 decimales en valor cuota, tasas técnicas y liquidaciones) y tipado fuerte para reducir errores en reglas complejas como la exclusividad `CCI`/`CPP` o el control de límites normativos.
  2. **Ecosistema maduro para sistemas transaccionales:** Spring Boot ofrece gestión declarativa de transacciones (`@Transactional`), seguridad robusta (`Spring Security`), validación declarativa y tareas programadas (`@Scheduled`) para cierres diarios NYSE y liquidaciones mensuales.
  3. **Estandarización empresarial y pruebas:** Facilita pruebas unitarias y de integración deterministas sobre reglas críticas antes de desplegar.
- **Trade-offs asumidos:**
  - *Consumo de recursos y arranque:* Mayor huella de memoria RAM y tiempo de inicio frente a runtimes más livianos, lo que puede influir en costos de contenedores pequeños.
  - *Verbosidad y curva del framework:* Requiere familiaridad con el modelo de inyección de dependencias y convenciones de Spring para evitar configuraciones innecesarias.
- **Alternativas tentativas:**
  - *C# / .NET (ASP.NET Core):* Alternativa equivalente en tipado fuerte, `decimal` nativo y ecosistema empresarial.
  - *TypeScript + Node.js (NestJS):* Unifica el lenguaje con el frontend y reduce consumo base, pero exige librerías externas estrictas para aritmética decimal financiera y carece del mismo estándar transaccional histórico en entornos financieros.
  - *Python (FastAPI / Django):* Muy expresivo para prototipado actuarial y cálculo numérico, pero con tipado dinámico en ejecución y menor rigor estructural en grandes bases de código empresariales.

---

### ADR-003: Supabase como Infraestructura

- **Estado:** Aceptada
- **Decisión:** Adoptar **Supabase** como plataforma de infraestructura gestionada para la persistencia relacional (**PostgreSQL** con el MER de 33 entidades) y servicios auxiliares de plataforma (almacenamiento de archivos/respaldos cuando se requiera).
- **Por qué de esta decisión:**
  1. **Motor PostgreSQL completo para el MER:** El modelo previsional exige integridad referencial estricta, claves compuestas (`relacion_laboral`, `cuenta_fondo`, `expediente_beneficiario`), tipos `NUMERIC` exactos a 6 decimales y garantías *append-only* sobre `registro_sistema`.
  2. **Velocidad de aprovisionamiento:** Provee base de datos gestionada, consola de administración, backups automáticos y almacenamiento sin requerir administración manual de servidores de base de datos.
  3. **Integración directa con Java/Spring Boot:** Se conecta mediante JDBC estándar (HikariCP + JPA/Hibernate o JDBC), manteniendo las consultas portables en SQL/PostgreSQL estándar.
- **Trade-offs asumidos:**
  - *Límites de conexiones y planes:* En entornos gestionados con recursos acotados, el pool de conexiones de Spring Boot debe dimensionarse cuidadosamente (y usar pooler/PgBouncer cuando aplique) para no saturar conexiones concurrentes.
  - *Riesgo de acoplamiento a servicios BaaS:* Si se adoptaran APIs propietarias de Supabase (Auth o Edge Functions) para lógica crítica en lugar de mantenerla en Spring Boot, aumentaría la fragmentación y el *vendor lock-in*; por ello se acota su uso principal a PostgreSQL e infraestructura.
- **Alternativas tentativas:**
  - *PostgreSQL autogestionado (Docker / VPS):* Elimina límites de proveedor y costos iniciales, pero transfiere al equipo la operación de backups, parches, TLS y alta disponibilidad.
  - *Amazon RDS / Google Cloud SQL / Azure Database for PostgreSQL:* Estándar corporativo de alta disponibilidad sin capa BaaS, aunque con mayor complejidad de configuración inicial y costo base.
  - *Bases NoSQL (Firebase / MongoDB):* Descartadas porque el dominio contable y previsional depende de múltiples relaciones N:M, integridad referencial estricta y transacciones multi-entidad.

---

### ADR-004: Modelo RBAC0 en el Backend

- **Estado:** Aceptada
- **Decisión:** Implementar el control de acceso mediante el modelo **RBAC0** (Control de Acceso Basado en Roles nivel 0) con **roles fijos resueltos en la capa de backend**, verificación persistente de `usuario.estado`, aislamiento estricto de contexto (`CCI` / `CPP` / `EMPLEADOR`) y gestión de sesiones/tokens en backend, sin tablas relacionales adicionales de roles, permisos ni sesiones en el MER.
- **Por qué de esta decisión:**
  1. **Dominio normado con roles estables (`RNF-05`):** Los roles del sistema (*Afiliado CCI/CPP*, *Empleador*, *Gestor de Recaudación y Cobranza*, *Analista de Operaciones*, *Gestor de Fondos CPP*, *Gestor de Inversiones / Cumplimiento*, *Gestor de Beneficios y Pagos* y *Auditor / Administrador*) responden a segregación regulatoria de funciones y no requieren creación dinámica de permisos en tiempo de ejecución.
  2. **Simplicidad y rendimiento (`RNF-04`):** Centralizar la matriz `rol -> permisos` en el backend (filtros y guards de Spring Security) evita joins repetitivos por cada petición, mantiene los permisos versionados junto al código y facilita pruebas unitarias y de integración deterministas.
  3. **Integridad operativa y trazabilidad (`UC-02`, `UC-04`, `RNF-03`):** Consultar `usuario.estado` (`activo` | `inactivo` | `bloqueado`) garantiza el bloqueo inmediato de sujetos inactivos, mientras todas las operaciones y cierres de sesión quedan registrados de forma inmutable en `registro_sistema`.
- **Trade-offs asumidos:**
  - *Rigidez ante cambios dinámicos:* Modificar qué permisos posee un rol requiere cambiar código en el backend y redesplegar; no existe administración de permisos personalizados desde interfaz gráfica.
  - *Un rol fijo por sujeto y gestión de revocación:* Mientras `usuario.rol` sea único y los permisos estén en backend, un usuario no combina múltiples roles ad-hoc; además, si se emiten tokens firmados, la revocación inmediata al cerrar sesión o bloquear cuenta exige validar estado en backend o mantener lista de revocación/sesión activa.
- **Alternativas tentativas:**
  - *RBAC dinámico / RBAC1-RBAC2 en base de datos:* Agregar tablas `rol`, `permiso`, `usuario_rol` y `rol_permiso` para permitir jerarquías o roles configurables por el usuario; descartado por innecesario para los roles cerrados del sistema actual.
  - *ABAC (Attribute-Based Access Control):* Políticas basadas en múltiples atributos dinámicos; aporta gran expresividad, pero incrementa significativamente la complejidad de auditoría y pruebas.
  - *Autorización delegada a RLS (Row Level Security) de Supabase:* Trasladar reglas de acceso a políticas SQL en PostgreSQL; descartado para evitar dividir las reglas de negocio y autorización fuera del backend Java + Spring Boot.
