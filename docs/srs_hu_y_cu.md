
# SRS: requisitos funcionales y no funcionales


## Requisitos funcionales

RF-01: Registro, autenticación y gestión de sesiones de usuarios empleadores o afiliados a cuentas CCI o CPP.

RF-02: Recepción y validación de aportes obligatorios mediante planillas de cotización de empleadores o aportes de trabajadores independientes en la cuenta CCI o CPP correspondiente.

RF-03: Recepción y validación de aportes voluntarios o de trabajadores independientes en cuentas CCI o CPP según corresponda.

RF-04: Control de mora y rezagos en los aportes para ambos tipos de cuenta.

RF-05: Conversión automática de aportes a cuotas de multifondos para CCI o al fondo único colectivo para CPP.

RF-06: Deducciones a los aportes por comisiones.

RF-07: Gestión de traspasos de cuotas entre multifondos CCI.

RF-08: Cálculo automático y diario del precio cuota de cada multifondo al cierre de mercado para los usuarios con CCI.

RF-09: Administración del fondo único colectivo para usuarios con CPP.

RF-10: Gestión sobre límites normativos para evitar sanciones.

RF-11: Registro y validación de derechohabientes de los usuarios.

RF-12: Procesamiento de expedientes por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez y orfandad) o invalidez.

RF-13: Administración de subsidios por maternidad, incapacidad temporal o préstamos exclusivos de usuarios con CPP.

RF-14: Proyección y comparación de retiros programados vs. rentas vitalicias según modalidad y atributos del usuario.

RF-15: Liquidación mensual de pensiones con descuentos de ley.

RF-16: Alerta de mora hacia empleadores de trabajadores dependientes (usuarios de CCI) y directamente a trabajadores independientes.

RF-17: El traspaso de cuotas entre multifondos CCI se realiza al cuarto día desde la confirmación de la operación, liquidado al valor de ese día.

RF-18: El cierre del mercado se sincronizará con el cierre de NYSE.

RF-19: Procesamiento actuarial mediante un motor de cálculo que utilice las tablas biométricas oficiales para generar proyecciones de retiro vs. renta y liquidaciones mensuales.

## No funcionales:

RNF-01: Precisión a 6 decimales del valor cuota.

RNF-02: Uso obligatorio de las tablas biométricas oficiales vigentes (por edad y sexo) dentro del motor de cálculo actuarial.

RNF-03: Registro de auditoría trazable de toda operación realizada en el sistema (usuario/proceso, fecha y hora, y cambios efectuados).

RNF-04: El sistema debe mantener una estructura dividida en capas que facilite el mantenimiento.

RNF-05: El sistema incorporará un modelo de RBAC0 para integridad y seguridad.

# Historias de usuarios


## Módulo 1: Acceso, Cuentas y Auditoría


### HU-01: Registro, autenticación y sesión por tipo de cuenta

Como usuario del sistema, quiero registrarme, autenticarme y gestionar mi sesión asociada a una cuenta de empleador, CCI o CPP, para operar de forma segura según mi tipo de cuenta.
Criterios de aceptación:
- Dado que un usuario solicita registro o inicia sesión en el sistema, cuando ingresa credenciales válidas y su contexto de cuenta, entonces el sistema habilita la sesión activa vinculada a su tipo de cuenta y rol correspondiente, permitiendo también el cierre seguro de sesión.
- Dado que un usuario intenta autenticarse con datos inválidos o sin cuenta/contexto válido, cuando envía la solicitud de acceso, entonces el sistema deniega el acceso y no abre sesión operativa.

### HU-02: Registro de auditoría trazable

Como Auditor / Administrador, quiero que toda operación efectuada quede registrada con usuario o proceso, fecha y hora, y cambios realizados, para auditar la actividad del sistema.
Criterios de aceptación:
- Dado que se ejecuta una operación relevante (creación, modificación, aprobación, cálculo, traspaso o liquidación), cuando la operación se procesa, entonces el sistema genera un registro de auditoría con identificador de usuario o proceso automático, marca de fecha y hora, y detalle de los valores o cambios efectuados.
- Dado que existen registros de auditoría almacenados, cuando se ejecuta una operación normal del sistema, entonces el sistema impide alterar o borrar dichos registros.

## Módulo 2: Aportes, Comisiones, Mora, Rezagos y Alertas


### HU-03: Recepción y validación de aportes obligatorios y planillas

Como Gestor de Recaudación y Cobranza, quiero recibir y validar planillas de cotización y aportes obligatorios en las cuentas correspondientes, para registrar las cotizaciones del período.
Criterios de aceptación:
- Dado que se envía una planilla de cotización o aporte obligatorio, cuando el sistema valida estructura, datos obligatorios, montos y correspondencia de afiliados, entonces los registros válidos pasan a estado válido y los inconsistentes quedan rechazados o pendientes de corrección con el detalle del error.

### HU-04: Recepción y validación de aportes voluntarios e independientes

Como afiliado / trabajador independiente, quiero registrar aportes voluntarios o de trabajador independiente en mi cuenta CCI o CPP según corresponda, para sumar ahorro adicional a mi cuenta.
Criterios de aceptación:
- Dado que se registra un aporte voluntario o de trabajador independiente, cuando el sistema verifica que la cuenta destino existe y admite el tipo de aporte (CCI o CPP), entonces el aporte validado queda registrado y asociado a la cuenta y al período correspondiente.
- Dado que la cuenta destino no existe o no admite el tipo de aporte indicado, cuando se intenta registrar el aporte, entonces el sistema rechaza la operación e informa el motivo.

### HU-05: Deducción de comisiones sobre aportes

Como Analista de Operaciones, quiero que el sistema aplique automáticamente las deducciones por comisiones sobre los aportes, para obtener el monto neto a acreditar o convertir.
Criterios de aceptación:
- Dado que un aporte sujeto a comisión es procesado, cuando el sistema aplica las reglas de comisión vigentes, entonces calcula y descuenta la comisión correspondiente y registra de forma auditable el monto bruto, la comisión descontada y el monto neto.

### HU-06: Control de mora y rezagos

Como Gestor de Recaudación y Cobranza, quiero identificar y controlar los aportes en mora y los rezagos en cuentas CCI y CPP, para gestionar las diferencias de cotización.
Criterios de aceptación:
- Dado que se evalúan aportes y cotizaciones en cuentas CCI o CPP, cuando existen aportes vencidos o aportes con inconsistencias de identificación/asignación, entonces el sistema los clasifica como mora o rezago respectivamente y conserva su estado y trazabilidad hasta su regularización o conciliación.

### HU-07: Alertas de mora a empleadores e independientes

Como Gestor de Recaudación y Cobranza, quiero que el sistema emita alertas de mora a empleadores de trabajadores dependientes en CCI y directamente a trabajadores independientes, para notificar el incumplimiento y promover el pago.
Criterios de aceptación:
- Dado que el sistema detecta una situación de mora, cuando corresponde a un trabajador dependiente en CCI o a un trabajador independiente, entonces genera la alerta dirigida al empleador o al trabajador independiente según aplique y deja constancia del período y monto en mora asociado.

## Módulo 3: Cuotas, Valorización NYSE, Traspasos y Límites Normativos


### HU-08: Conversión automática de aportes a cuotas

Como afiliado, quiero que mis aportes se conviertan automáticamente en cuotas de multifondos para CCI o del fondo único colectivo para CPP, para ver reflejada mi participación en cuotas.
Criterios de aceptación:
- Dado que un aporte y sus deducciones correspondientes han sido aplicados, cuando el sistema ejecuta la conversión, entonces calcula las cuotas según el fondo aplicable (multifondos en CCI o fondo único colectivo en CPP) y refleja la participación en la cuenta.

### HU-09: Cálculo diario del valor cuota sincronizado con NYSE

Como Sistema de Valorización NYSE, quiero calcular automáticamente cada día el precio cuota de cada multifondo para CCI al cierre sincronizado con NYSE con precisión de 6 decimales, para mantener el valor actualizado de las cuentas CCI.
Criterios de aceptación:
- Dado que se alcanza el cierre diario sincronizado con NYSE, cuando corre el proceso de valorización para multifondos CCI, entonces el sistema calcula y almacena el valor cuota de cada multifondo con precisión de 6 decimales.

### HU-10: Administración del fondo único colectivo en CPP

Como Gestor de Fondos CPP, quiero administrar el fondo único colectivo correspondiente a usuarios CPP, para operar las cuentas y movimientos de este régimen.
Criterios de aceptación:
- Dado que un Gestor de Fondos CPP opera sobre el módulo del fondo único colectivo, cuando gestiona operaciones y estados de este fondo, entonces el sistema aplica las acciones únicamente sobre cuentas CPP y restringe su uso a cuentas no pertenecientes a este régimen.

### HU-11: Gestión y liquidación de traspasos de cuotas a los 4 días

Como afiliado CCI, quiero solicitar el traspaso de cuotas entre multifondos y que se liquide al valor del cuarto día desde la confirmación, para mover mi saldo entre fondos.
Criterios de aceptación:
- Dado que un afiliado CCI registra una solicitud de traspaso entre multifondos de su cuenta, cuando la operación es confirmada, entonces el sistema ejecuta y liquida el traspaso al valor del cuarto día desde dicha confirmación, respetando la precisión de 6 decimales cuando aplique.

### HU-12: Control de límites normativos

Como Gestor de Inversiones / Cumplimiento, quiero controlar los límites normativos de los fondos, para evitar sanciones regulatorias.
Criterios de aceptación:
- Dado que se evalúan operaciones o posiciones de los fondos frente a los límites normativos configurados, cuando se detecta que una operación o posición supera o compromete un límite, entonces el sistema bloquea o alerta la operación según la regla definida y registra el evento.

## Módulo 4: Beneficios, Prestaciones CPP, Motor Actuarial y Liquidaciones


### HU-13: Registro y validación de derechohabientes

Como afiliado, quiero registrar y validar los derechohabientes vinculados a mi cuenta, para tener identificados a los beneficiarios con derecho.
Criterios de aceptación:
- Dado que se registran los datos de derechohabientes asociados a un usuario, cuando se valida su información, entonces los derechohabientes validados quedan disponibles para su uso en expedientes y cálculos actuariales.

### HU-14: Procesamiento de expedientes de pensión

Como Gestor de Beneficios y Pagos, quiero procesar expedientes por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez y orfandad) o invalidez, para gestionar el otorgamiento de la prestación correspondiente.
Criterios de aceptación:
- Dado que se inicia o gestiona un expediente para las causales de retiro anticipado, vejez, fallecimiento o invalidez, cuando se crea, valida o avanza el estado del expediente, entonces el sistema actualiza el estado y registra fecha, responsable y motivo de cada cambio.

### HU-15: Subsidios y préstamos exclusivos para CPP

Como Gestor de Beneficios y Pagos, quiero administrar subsidios por maternidad, incapacidad temporal o préstamos exclusivos de usuarios CPP, para gestionar estas prestaciones propias del régimen CPP.
Criterios de aceptación:
- Dado que se tramita una solicitud de subsidio por maternidad, subsidio por incapacidad temporal o préstamo, cuando la cuenta pertenece a CPP, entonces el sistema permite gestionar la solicitud; cuando pertenece a una cuenta no habilitada para este régimen, entonces el sistema impide el acceso.

### HU-16: Proyección y comparación de retiro programado vs. renta vitalicia

Como Gestor de Beneficios y Pagos, quiero generar proyecciones y comparar retiros programados frente a rentas vitalicias según modalidad y atributos del usuario usando el motor actuarial y tablas biométricas oficiales, para evaluar las opciones de pensión.
Criterios de aceptación:
- Dado que se solicita una proyección o comparación de modalidades de pensión para un usuario, cuando el motor actuarial ejecuta el cálculo según modalidad y atributos del afiliado, entonces emplea obligatoriamente las tablas biométricas oficiales vigentes por edad y sexo y presenta la comparación entre retiro programado y renta vitalicia.

### HU-17: Liquidación mensual de pensiones con descuentos de ley

Como Gestor de Beneficios y Pagos, quiero generar la liquidación mensual de pensiones con los descuentos de ley mediante el motor actuarial, para emitir montos líquidos correctos y trazables.
Criterios de aceptación:
- Dado que se ejecuta el proceso de liquidación mensual para las pensiones activas, cuando el sistema calcula los haberes mediante el motor actuarial y las tablas biométricas oficiales vigentes, entonces aplica y detalla los descuentos de ley sobre el haber bruto, obtiene el monto neto a pagar y genera su registro de auditoría.

# Diagramas de casos de Uso


## 1) Gestión de Acceso, Cuentas (CCI / CPP) y Auditoría Trazable.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_1.png)

- Actores: Usuario (CCI / CPP / Empleador), Auditor / Administrador y Sistema.
- Objetivo: Permitir el registro, autenticación y control de sesión de los usuarios vinculados a su régimen previsional (CCI o CPP) o rol, garantizando que toda operación relevante quede registrada de forma inmutable en la bitácora de auditoría para su posterior revisión.
Flujo Principal:
1. El usuario (Afiliado/CCI, Afiliado/CPP o Empleador) selecciona registro (UC-01) o inicio de sesión (UC-02) e ingresa sus credenciales junto con el contexto correspondiente (CCI, CPP o EMPLEADOR).
2. El sistema valida las credenciales, verifica que el sujeto/cuenta esté activo y comprueba que el rol tenga permiso para operar en ese contexto.
3. Si corresponde a un registro nuevo, el sistema crea el perfil/cuenta o vincula el contexto organizacional y asigna los permisos iniciales.
4. El sistema habilita la sesión activa con el contexto y rol verificados (o deniega el acceso sin abrir sesión si falla la validación).
5. (Inclusión UC-04) El sistema registra automáticamente el evento en la bitácora de auditoría inmutable con: identificador de usuario o proceso, fecha y hora, contexto, tipo de operación y resultado.
6. Cuando el usuario solicita cerrar sesión, el sistema invalida el token/sesión activa y registra el cierre mediante UC-04.

## 2) Gestión de Aportes, Comisiones, Mora, Rezagos y Alertas Previsionales.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_2.png)

- Actores: Empleador, Gestor de Recaudación y Cobranza, Afiliado / Independiente, Analista de Operaciones y Sistema.
- Objetivo: Recibir, validar y clasificar los aportes obligatorios, voluntarios y de trabajadores independientes en cuentas CCI y CPP; aplicar las deducciones de comisiones vigentes; controlar la mora y los rezagos con trazabilidad; y emitir alertas de mora oportunas.
Flujo Principal:
1. El Empleador envía una planilla con aportes obligatorios (UC-05), o el Afiliado / Independiente registra un aporte voluntario o de trabajador independiente en su cuenta CCI o CPP (UC-06).
2. El Sistema valida la estructura, datos obligatorios, montos, existencia/compatibilidad de cuenta (CCI o CPP) y correspondencia de afiliados o período.
3. Si el registro es inconsistente, el Sistema lo marca como rechazado o pendiente de corrección con el detalle del error.
4. Si es válido, el Sistema aprueba el registro para el período correspondiente y ejecuta UC-07 (Deducir comisiones sobre aportes): calcula y descuenta la comisión vigente según las reglas configuradas.
5. El Sistema registra de forma auditable el monto bruto, la comisión descontada y el monto neto listo para la conversión a cuotas.

## 3) Gestión de Cuotas, Valorización Sincronizada con NYSE, Traspasos a 4 Días y Control de Límites Normativos.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_3.png)

- Actores: Afiliado, Sistema de Valorización NYSE, Gestor de Fondos CPP y Gestor de Inversiones / Cumplimiento.
- Objetivo: Convertir los aportes netos en cuotas de multifondos (CCI) o del fondo único colectivo (CPP), calcular diariamente el valor cuota sincronizado con el cierre de NYSE con precisión de seis decimales, administrar el fondo único colectivo CPP, ejecutar y liquidar traspasos de cuotas entre multifondos CCI al cuarto día desde su confirmación y controlar el cumplimiento de los límites normativos.
Flujo Principal (Conversión a Cuotas y Valorización NYSE):
1. Una vez aplicado el aporte y deducidas las comisiones correspondientes, el Sistema ejecuta UC-11 (Convertir aportes a cuotas) para asignar cuotas en multifondos (si la cuenta es CCI) o en el fondo único colectivo (si es CPP).
2. Al alcanzarse el cierre diario sincronizado con NYSE, el Sistema de Valorización NYSE calcula automáticamente y almacena el precio cuota de cada multifondo para CCI con precisión de 6 decimales.
3. El Sistema actualiza la participación en cuotas reflejada en la cuenta del Afiliado.

## 4) Gestión de Beneficios, Prestaciones CPP, Motor Actuarial y Liquidación de Pensiones.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_4.png)

- Actores: Afiliado, Gestor de Beneficios y Pagos y Motor Actuarial.
- Objetivo: Registrar y validar derechohabientes, tramitar expedientes de pensión por las cuatro causales (retiro anticipado, vejez, fallecimiento e invalidez), administrar subsidios y préstamos exclusivos de cuentas CPP, generar proyecciones comparativas entre retiro programado y renta vitalicia (UC-19: Consultar proyección retiro programado vs. renta vitalicia), y emitir liquidaciones mensuales de pensiones con descuentos de ley y trazabilidad completa.
Flujo Principal:
1. El Gestor de Beneficios y Pagos inicia o gestiona un expediente de pensión por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez/orfandad) o invalidez (UC-17).
2. El Afiliado registra y valida los datos de los derechohabientes del usuario para dejarlos disponibles en el expediente y en los cálculos actuariales.
3. El Sistema valida la información del expediente y de los derechohabientes según la causal correspondiente.
4. Al avanzar el estado del expediente, el Sistema actualiza el estado y registra fecha, responsable y motivo del cambio.

# Matriz de Trazabilidad


| RF | Requisito (resumen) | HU | UC | Rol / Actor principal |
| --- | --- | --- | --- | --- |
| RF-01 | Registro, autenticación y sesión (CCI, CPP, Empleador) | HU-01 | UC-01, UC-02 | Afiliado / Empleador |
| RF-02 | Recepción y validación de aportes obligatorios (planillas) | HU-03 | UC-05 | Empleador (envía) / Gestor de Recaudación y Cobranza (valida) |
| RF-03 | Aportes voluntarios e independientes (CCI / CPP) | HU-04 | UC-06 | Afiliado / Independiente |
| RF-04 | Control de mora y rezagos (CCI / CPP) | HU-06 | UC-08, UC-10 | Gestor de Recaudación y Cobranza / Sistema |
| RF-05 | Conversión automática de aportes a cuotas | HU-08 | UC-11 | Sistema |
| RF-06 | Deducción de comisiones sobre aportes | HU-05 | UC-07 | Analista de Operaciones / Sistema |
| RF-07 | Gestión de traspasos entre multifondos (CCI) | HU-11 | UC-14 | Afiliado (CCI) |
| RF-08 | Cálculo diario del valor cuota al cierre (6 decimales, CCI) | HU-09 | UC-12 | Sistema de Valorización NYSE |
| RF-09 | Administración del fondo único colectivo CPP | HU-10 | UC-13 | Gestor de Fondos CPP |
| RF-10 | Control de límites normativos | HU-12 | UC-15 | Gestor de Inversiones / Cumplimiento |
| RF-11 | Registro y validación de derechohabientes | HU-13 | UC-16 | Afiliado (registra) / Gestor de Beneficios y Pagos (valida) |
| RF-12 | Procesamiento de expedientes de pensión (4 causales) | HU-14 | UC-17 | Gestor de Beneficios y Pagos |
| RF-13 | Subsidios y préstamos exclusivos CPP | HU-15 | UC-18 | Gestor de Beneficios y Pagos |
| RF-14 | Proyección y comparación retiro programado vs. renta vitalicia (`UC-19: Consultar proyección retiro programado vs. renta vitalicia`) | HU-16 | UC-19 | Afiliado (consulta) / Motor Actuarial |
| RF-15 | Liquidación mensual de pensiones con descuentos de ley | HU-17 | UC-20 | Gestor de Beneficios y Pagos / Motor Actuarial |
| RF-16 | Alertas de mora (empleadores CCI e independientes) | HU-07 | UC-09 | Gestor de Recaudación y Cobranza / Sistema |
| RF-17 | Liquidación de traspasos entre multifondos CCI al 4.º día desde confirmación | HU-11 | UC-14 | Sistema |
| RF-18 | Sincronización del cierre diario con NYSE | HU-09 | UC-12 | Sistema de Valorización NYSE |
| RF-19 | Procesamiento actuarial con tablas biométricas oficiales | HU-16, HU-17 | UC-19, UC-20 | Motor Actuarial |

# Glosario y Siglas

| Término / Sigla | Definición |
| :--- | :--- |
| **CCI** | Régimen de Capitalización Individual con cuentas individuales administradas en hasta cinco multifondos según perfil de riesgo. |
| **CPP** | Régimen de Caja de Previsión Profesional operado mediante un fondo único colectivo y prestaciones adicionales (subsidios y préstamos). |
| **Derechohabiente** | Familiar o beneficiario previsional del afiliado con derecho a pensión (equivale a la entidad `beneficiario_previsional` del MER). |
| **Causales de pensión** | *Retiro anticipado*, *Vejez* (jubilación ordinaria), *Invalidez* y *Fallecimiento* (pensión de sobrevivencia: viudez y orfandad). |
| **Gestor de Beneficios y Pagos** | Rol canónico responsable de procesar expedientes de pensión, prestaciones CPP y liquidaciones mensuales. |
| **NYSE** | Bolsa de Valores de Nueva York (*New York Stock Exchange*), utilizada como referencia para el cierre diario de valorización. |
| **RBAC0** | Control de Acceso Basado en Roles básico (*Role-Based Access Control*, nivel 0). |

