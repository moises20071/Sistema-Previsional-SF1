
# SRS: requisitos funcionales y no funcionales


## Requisitos funcionales

RF-01: Registro, autenticación y gestión de sesiones de usuarios empleadores o afiliados a cuentas CCI o CPP.

RF-02: Recepción y validación de aportes obligatorios mediante planillas de cotización de empleadores o aportes de trabajadores independientes en la cuenta CCI o CPP correspondiente.

RF-03: Recepción y validación de aportes voluntarios o de trabajadores independientes en cuentas CCI o CPP según corresponda.

RF-04: Control de mora y rezagos en los aportes para ambos tipos de cuenta.

RF-05: Conversión automática de aportes a cuotas de hasta cinco multifondos para CCI (desde perfil Conservador en renta fija hasta Agresivo en renta variable) o al fondo único colectivo para CPP.

RF-06: Deducciones a los aportes por comisiones de administración y prima del seguro colectivo de invalidez y fallecimiento.

RF-07: Gestión de traspasos parciales o totales de cuotas entre multifondos CCI.

RF-08: Cálculo automático y diario del valor cuota de cada multifondo al cierre de mercado para los usuarios con CCI.

RF-09: Administración del fondo único colectivo para usuarios con CPP.

RF-10: Gestión sobre límites normativos de inversión por emisor y por instrumento financiero para evitar sanciones.

RF-11: Registro y validación de derechohabientes de los usuarios.

RF-12: Procesamiento de expedientes por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez y orfandad) o invalidez.

RF-13: Administración de subsidios por maternidad, incapacidad temporal o préstamos exclusivos de usuarios con CPP.

RF-14: Proyección y comparación de retiros programados (con recálculo anual según saldo en cuotas y rentabilidad) vs. rentas vitalicias (Inmediata o Diferida) mediante tasas de descuento técnico según modalidad y atributos del usuario.

RF-15: Liquidación mensual de pensiones con descuentos de ley (descuento de salud e impuesto a la renta).

RF-16: Emisión de alertas de mora y rezagos hacia empleadores de trabajadores dependientes (en CCI y CPP) y directamente a trabajadores independientes.

RF-17: El traspaso parcial o total de cuotas entre multifondos CCI se realiza al cuarto día hábil bursátil (calendario NYSE) siguiente desde la confirmación de la operación, liquidado al valor cuota de ese día.

RF-18: El cierre del mercado se sincronizará con el cierre de NYSE.

RF-19: Procesamiento actuarial mediante un motor de cálculo que utilice las tablas biométricas oficiales vigentes (por edad y sexo) y tasas de descuento técnico para generar proyecciones de retiro vs. renta y liquidaciones mensuales.

RF-20: Generación de deuda presunta ejecutiva, cálculo de recargos por mora previsional y gestión de cobranza previsional para cuentas CCI y CPP.

## No funcionales:

RNF-01: Precisión a 6 decimales del valor cuota.

RNF-02: Uso obligatorio de las tablas biométricas oficiales vigentes (por edad y sexo) dentro del motor de cálculo actuarial.

RNF-03: Registro de auditoría trazable de toda operación realizada en el sistema (usuario/proceso, fecha y hora, y cambios efectuados).

RNF-04: El sistema debe mantener una estructura dividida en capas que facilite el mantenimiento.

RNF-05: El sistema incorporará un modelo de RBAC0 para integridad y seguridad.

## Reglas de dominio y compatibilidad de regímenes

- **Exclusividad de régimen por cuenta:** Cada `cuenta_afiliado` pertenece a un único régimen (`CCI` o `CPP`), mutuamente excluyente. Toda operación exclusiva de CCI (`UC-12`, `UC-14`) o de CPP (`UC-13`, `UC-18`) debe validar previamente el régimen de la cuenta destino y rechazar el acceso si no corresponde.
- **Compatibilidad Régimen × Modalidad Laboral y destinatario de alertas (`RF-02`, `RF-03`, `RF-16`):**

| Régimen | Trabajador Dependiente (con Empleador) | Trabajador Independiente | Destinatario de alertas de mora y rezagos (`UC-09`) |
| --- | --- | --- | --- |
| **CCI** | Admitido (planilla obligatoria y aportes voluntarios) | Admitido (aportes obligatorios e independientes/voluntarios) | Empleador (dependientes) / Afiliado independiente (independientes) |
| **CPP** | Admitido (planilla obligatoria y aportes voluntarios) | Admitido (aportes obligatorios e independientes/voluntarios) | Empleador (dependientes) / Afiliado independiente (independientes) |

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

## Módulo 2: Aportes, Deducciones, Mora, Rezagos, Alertas y Cobranza


### HU-03: Recepción y validación de aportes obligatorios y planillas

Como Gestor de Recaudación y Cobranza, quiero recibir y validar planillas de cotización y aportes obligatorios en las cuentas correspondientes, para registrar las cotizaciones del período.
Criterios de aceptación:
- Dado que se envía una planilla de cotización o aporte obligatorio, cuando el sistema valida estructura, datos obligatorios, monto total y estado de cabecera, correspondencia de afiliados y vínculo laboral vigente para dependientes CCI o CPP, entonces los registros válidos pasan a estado válido y los inconsistentes quedan rechazados o pendientes de corrección con el detalle del error.

### HU-04: Recepción y validación de aportes voluntarios e independientes

Como afiliado / trabajador independiente, quiero registrar aportes voluntarios o de trabajador independiente en mi cuenta CCI o CPP según corresponda, para sumar ahorro adicional a mi cuenta.
Criterios de aceptación:
- Dado que se registra un aporte voluntario o de trabajador independiente, cuando el sistema verifica que la cuenta destino existe y admite el tipo de aporte (CCI o CPP), entonces el aporte validado queda registrado y asociado a la cuenta y al período correspondiente.
- Dado que la cuenta destino no existe o no admite el tipo de aporte indicado, cuando se intenta registrar el aporte, entonces el sistema rechaza la operación e informa el motivo.

### HU-05: Deducción de comisiones y prima de seguro sobre aportes

Como Analista de Operaciones, quiero que el sistema aplique automáticamente las deducciones por comisiones de administración y prima del seguro colectivo de invalidez y fallecimiento sobre los aportes, para obtener el monto neto a acreditar o convertir.
Criterios de aceptación:
- Dado que un aporte sujeto a deducciones es procesado, cuando el sistema aplica las reglas vigentes de comisión de administración y prima del seguro colectivo de invalidez y fallecimiento, entonces calcula y descuenta ambos conceptos y registra de forma auditable el monto bruto, la comisión descontada, la prima de seguro descontada y el monto neto.

### HU-06: Control de mora y rezagos

Como Gestor de Recaudación y Cobranza, quiero identificar y controlar los aportes en mora y los rezagos en cuentas CCI y CPP, para gestionar las diferencias de cotización.
Criterios de aceptación:
- Dado que se evalúan aportes y cotizaciones en cuentas CCI o CPP, cuando existen aportes vencidos o aportes con inconsistencias de identificación/asignación, entonces el sistema los clasifica como mora o rezago respectivamente y conserva su estado y trazabilidad hasta su regularización o conciliación.

### HU-07: Alertas de mora y rezagos a empleadores e independientes

Como Gestor de Recaudación y Cobranza, quiero que el sistema emita alertas de mora y rezagos a empleadores de trabajadores dependientes (en CCI y CPP) y directamente a trabajadores independientes, para notificar el incumplimiento o inconsistencia y promover su regularización.
Criterios de aceptación:
- Dado que el sistema detecta una situación de mora o un aporte clasificado como rezago, cuando corresponde a un trabajador dependiente (en CCI o CPP) o a un trabajador independiente, entonces genera la alerta dirigida al empleador o al trabajador independiente según aplique y deja constancia del período, motivo (mora o rezago) y monto asociado.

### HU-18: Generación de deuda presunta ejecutiva y cobranza por mora

Como Gestor de Recaudación y Cobranza, quiero generar deuda presunta ejecutiva y gestionar la cobranza previsional cuando exista mora patronal o incumplimiento persistente, para recuperar las cotizaciones impagas con sus recargos de ley.
Criterios de aceptación:
- Dado que existen cotizaciones vencidas clasificadas en mora previsional sin regularización dentro del plazo establecido, cuando el Gestor de Recaudación y Cobranza o el proceso automático ejecuta la determinación de deuda, entonces el sistema genera la deuda presunta ejecutiva con el detalle de períodos, monto base, intereses/recargos aplicables y estado de gestión de cobranza.
- Dado que existe una deuda presunta ejecutiva en cobranza, cuando el deudor realiza el pago o cambia la etapa de gestión (notificación, convenio, cobro ejecutivo o cancelación), entonces el sistema actualiza el estado de la cobranza y registra la trazabilidad de cada acción en auditoría.

## Módulo 3: Cuotas, Valorización NYSE, Traspasos y Límites Normativos


### HU-08: Conversión automática de aportes a cuotas

Como afiliado, quiero que mis aportes se conviertan automáticamente en cuotas de hasta cinco multifondos para CCI (de Conservador a Agresivo) o del fondo único colectivo para CPP, para ver reflejada mi participación en cuotas.
Criterios de aceptación:
- Dado que un aporte y sus deducciones correspondientes han sido aplicados, cuando el sistema ejecuta la conversión, entonces calcula las cuotas según el fondo aplicable (hasta cinco multifondos con distinto perfil de riesgo en CCI o fondo único colectivo en CPP) y refleja la participación en la cuenta.

### HU-09: Cálculo diario del valor cuota sincronizado con NYSE

Como Sistema de Valorización NYSE, quiero calcular automáticamente cada día el valor cuota de cada multifondo para CCI al cierre sincronizado con NYSE con precisión de 6 decimales, para mantener el valor actualizado de las cuentas CCI.
Criterios de aceptación:
- Dado que se alcanza el cierre diario sincronizado con NYSE, cuando corre el proceso de valorización para multifondos CCI, entonces el sistema calcula y almacena el valor cuota de cada multifondo con precisión de 6 decimales.

### HU-10: Administración del fondo único colectivo en CPP

Como Gestor de Fondos CPP, quiero administrar el fondo único colectivo correspondiente a usuarios CPP, para operar las cuentas y movimientos de este régimen.
Criterios de aceptación:
- Dado que un Gestor de Fondos CPP opera sobre el módulo del fondo único colectivo, cuando gestiona operaciones y estados de este fondo, entonces el sistema aplica las acciones únicamente sobre cuentas CPP y restringe su uso a cuentas no pertenecientes a este régimen.

### HU-11: Gestión y liquidación de traspasos de cuotas al 4.º día hábil

Como afiliado CCI, quiero solicitar el traspaso parcial o total de cuotas entre multifondos y que se liquide al valor del cuarto día hábil bursátil (calendario NYSE) siguiente a la confirmación, para mover mi saldo entre fondos.
Criterios de aceptación:
- Dado que un afiliado CCI registra una solicitud de traspaso parcial o total entre multifondos de su cuenta, cuando la operación es confirmada, entonces el sistema ejecuta y liquida el traspaso al valor cuota del cuarto día hábil bursátil (calendario NYSE) siguiente a dicha confirmación, respetando la precisión de 6 decimales.

### HU-12: Control de límites normativos

Como Gestor de Inversiones / Cumplimiento, quiero controlar los límites normativos de los fondos por emisor e instrumento financiero, para evitar sanciones regulatorias.
Criterios de aceptación:
- Dado que se evalúan operaciones o posiciones de los fondos frente a los límites normativos configurados por emisor y por instrumento, cuando se detecta que una operación o posición supera o compromete un límite, entonces el sistema bloquea o alerta la operación según la regla definida y registra el evento.

## Módulo 4: Beneficios, Prestaciones CPP, Motor Actuarial y Liquidaciones


### HU-13: Registro y validación de derechohabientes

Como afiliado, quiero registrar los derechohabientes vinculados a mi cuenta para que el Gestor de Beneficios y Pagos valide su derecho previsional, y así tener identificados a los beneficiarios elegibles.
Criterios de aceptación:
- Dado que el afiliado registra los datos de sus derechohabientes, cuando el Gestor de Beneficios y Pagos (con apoyo del Sistema) valida la documentación y requisitos de parentesco, edad o discapacidad, entonces los derechohabientes validados quedan disponibles para su uso en expedientes y cálculos actuariales.

### HU-14: Procesamiento de expedientes de pensión

Como Gestor de Beneficios y Pagos, quiero procesar expedientes por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez y orfandad) o invalidez, para gestionar el otorgamiento de la prestación correspondiente.
Criterios de aceptación:
- Dado que se inicia o gestiona un expediente para las causales de retiro anticipado, vejez, fallecimiento o invalidez, cuando se crea, valida o avanza el estado del expediente, entonces el sistema actualiza el estado y registra fecha, responsable y motivo de cada cambio.

### HU-15: Subsidios y préstamos exclusivos para CPP

Como Gestor de Beneficios y Pagos, quiero administrar subsidios por maternidad, incapacidad temporal o préstamos exclusivos de usuarios CPP, para gestionar estas prestaciones propias del régimen CPP.
Criterios de aceptación:
- Dado que se tramita una solicitud de subsidio por maternidad, subsidio por incapacidad temporal o préstamo, cuando la cuenta pertenece a CPP, entonces el sistema permite gestionar la solicitud; cuando pertenece a una cuenta no habilitada para este régimen, entonces el sistema impide el acceso.

### HU-16: Proyección y comparación de retiro programado vs. renta vitalicia

Como Gestor de Beneficios y Pagos, quiero generar proyecciones y comparar retiros programados (con recálculo anual según saldo en cuotas y rentabilidad) frente a rentas vitalicias (Inmediata o Diferida) usando el motor actuarial, tablas biométricas oficiales y tasas de descuento técnico, para evaluar las opciones de pensión.
Criterios de aceptación:
- Dado que se solicita una proyección o comparación de modalidades de pensión para un usuario, cuando el motor actuarial ejecuta el cálculo según modalidad (Retiro Programado con recálculo anual o Renta Vitalicia Inmediata/Diferida) y atributos del afiliado, entonces emplea obligatoriamente las tablas biométricas oficiales vigentes por edad y sexo y las tasas de descuento técnico aplicables, presentando la comparación entre ambas modalidades.

### HU-17: Liquidación mensual de pensiones con descuentos de ley

Como Gestor de Beneficios y Pagos, quiero generar la liquidación mensual de pensiones con los descuentos de ley (salud e impuesto a la renta) mediante el motor actuarial, para emitir montos líquidos correctos y trazables.
Criterios de aceptación:
- Dado que se ejecuta el proceso de liquidación mensual para las pensiones activas, cuando el sistema calcula los haberes mediante el motor actuarial y las tablas biométricas oficiales vigentes, entonces aplica y detalla los descuentos de ley (descuento de salud e impuesto a la renta) sobre el haber bruto, obtiene el monto neto a pagar y genera su registro de auditoría.

# Diagramas de casos de Uso


## 1) Gestión de Acceso, Cuentas (CCI / CPP) y Auditoría Trazable.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_1.png)

- Actores: Usuario (CCI / CPP / Empleador), Auditor / Administrador y Sistema.
- Objetivo: Permitir el registro, autenticación y control de sesión de los usuarios vinculados a su régimen previsional (CCI o CPP) o rol, garantizando que toda operación relevante quede registrada de forma inmutable en la bitácora de auditoría para su posterior revisión.
Flujo Principal:
1. El usuario (Afiliado/CCI, Afiliado/CPP o Empleador) selecciona registro (UC-01) o inicio de sesión (UC-02) e ingresa sus credenciales junto con el contexto correspondiente (CCI, CPP o EMPLEADOR).
2. El sistema valida las credenciales, verifica que el sujeto/cuenta esté activo y comprueba que el rol tenga permiso para operar en ese contexto.
3. Si corresponde a un registro nuevo, el sistema crea el perfil/cuenta en estado activo, vincula el contexto organizacional y asigna el rol fijo correspondiente (cuyos permisos RBAC0 se resuelven en el backend).
4. El sistema habilita la sesión activa con el contexto y rol verificados (o deniega el acceso sin abrir sesión si falla la validación).
5. El sistema registra automáticamente el evento en la bitácora de auditoría inmutable con: identificador de usuario o proceso, fecha y hora, contexto, tipo de operación y resultado.
6. Cuando el usuario solicita cerrar sesión, el sistema invalida el token/sesión activa y registra el cierre mediante UC-04.

## 2) Gestión de Aportes, Deducciones, Mora, Rezagos, Alertas y Cobranza Previsional.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_2.png)

- Actores: Empleador, Gestor de Recaudación y Cobranza, Afiliado / Independiente, Analista de Operaciones y Sistema.
- Objetivo: Recibir, validar y clasificar los aportes obligatorios, voluntarios y de trabajadores independientes en cuentas CCI y CPP; aplicar las deducciones de comisiones de administración y prima del seguro colectivo de invalidez y fallecimiento vigentes; controlar y conciliar la mora y los rezagos con trazabilidad; emitir alertas oportunas de mora y rezagos; y generar deuda presunta ejecutiva con gestión de cobranza previsional.

Flujo Principal (Recepción, Validación y Deducciones — `UC-05`, `UC-06`, `UC-07`):
1. El Empleador envía una planilla con aportes obligatorios (`UC-05`), o el Afiliado / Independiente registra un aporte voluntario o de trabajador independiente en su cuenta CCI o CPP (`UC-06`).
2. El Sistema valida estructura, datos obligatorios, monto total de cabecera, existencia/compatibilidad de cuenta (CCI o CPP), vínculo laboral vigente para dependientes y período.
3. Si el registro presenta inconsistencias de identificación o asignación, el Sistema lo marca como rechazado o pendiente de corrección con el detalle del error (derivándolo al flujo de rezagos `UC-08`).
4. Si es válido, el Sistema aprueba el registro para el período correspondiente y ejecuta `UC-07` (*Deducir comisiones y prima de seguro sobre aportes válidos*, supervisado por el Analista de Operaciones): calcula y descuenta la comisión de administración y la prima del seguro colectivo de invalidez y fallecimiento según las reglas configuradas.
5. El Sistema registra de forma auditable el monto bruto, la comisión descontada, la prima de seguro descontada y el monto neto listo para la conversión a cuotas.

Flujo de Control de Mora, Rezagos y Cobranza (`UC-08`, `UC-09`, `UC-10`, `UC-21`):
1. **Control de mora y rezagos (`UC-08`):** El Sistema y el Gestor de Recaudación y Cobranza evalúan periódicamente las obligaciones de cotización y los aportes recibidos en CCI y CPP; las cotizaciones vencidas impagas se clasifican como **mora** y los pagos sin afiliado identificado o con inconsistencias de asignación se registran como **rezago**, conservando período, monto y estado trazable.
2. **Emisión de alertas (`UC-09`):** Al detectarse mora o rezagos, el Sistema (bajo supervisión del Gestor de Recaudación y Cobranza) genera y envía la alerta correspondiente al **Empleador** (para trabajadores dependientes CCI o CPP) o directamente al **Afiliado / Independiente**, dejando constancia del período, monto y tipo de alerta (`mora` o `rezago`).
3. **Conciliación y reingreso (`UC-10`):** Cuando el Empleador o el Gestor de Recaudación y Cobranza regulariza la identificación o corrige las líneas observadas en rezago o mora, el Sistema revalida las líneas mediante `UC-08`, ejecuta `UC-07` sobre los montos válidos y habilita el aporte neto para su acreditación en cuotas.
4. **Deuda presunta ejecutiva y cobranza previsional (`UC-21`):** Cuando la mora previsional persiste tras las alertas o supera el plazo de regularización, el Sistema y el Gestor de Recaudación y Cobranza determinan la deuda presunta ejecutiva (con períodos, monto base e intereses/recargos aplicables) y gestionan el proceso de cobranza previsional hasta su pago o conciliación.

## 3) Gestión de Cuotas, Valorización Sincronizada con NYSE, Traspasos a 4 Días Hábiles y Control de Límites Normativos.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_3.png)

- Actores: Afiliado (CCI / CPP), Sistema de Valorización NYSE, Gestor de Fondos CPP y Gestor de Inversiones / Cumplimiento.
- Objetivo: Convertir los aportes netos en cuotas de hasta cinco multifondos (CCI) o del fondo único colectivo (CPP), calcular diariamente el valor cuota sincronizado con el cierre de NYSE con precisión de seis decimales, administrar el fondo único colectivo CPP, ejecutar y liquidar traspasos parciales o totales de cuotas entre multifondos CCI al cuarto día hábil bursátil siguiente a su confirmación y controlar el cumplimiento de los límites normativos por emisor e instrumento.

Flujo Principal (Conversión a Cuotas y Valorización NYSE — `UC-11`, `UC-12`):
1. **Conversión de aportes netos (`UC-11`):** Una vez aplicado el aporte y deducidas las comisiones y primas de seguro correspondientes, el Sistema convierte el monto neto usando el valor cuota vigente en hasta cinco multifondos (si la cuenta es CCI) o en el fondo único colectivo (si es CPP) y actualiza la participación en cuotas reflejada en la cuenta del Afiliado.
2. **Valorización diaria al cierre NYSE (`UC-12`):** Al alcanzarse el cierre diario sincronizado con NYSE, el Sistema de Valorización NYSE calcula automáticamente el patrimonio neto dividido por el total de cuotas vigentes y almacena el valor cuota de cada multifondo CCI con precisión de 6 decimales.

Flujos de Administración CPP, Traspasos y Límites (`UC-13`, `UC-14`, `UC-15`):
1. **Administración del fondo único colectivo CPP (`UC-13`):** El Gestor de Fondos CPP opera sobre cuentas exclusivamente de régimen CPP para administrar los movimientos y estados del fondo único colectivo (validando el cumplimiento normativo mediante `UC-15` y bloqueando cualquier cuenta CCI).
2. **Traspaso de cuotas entre multifondos CCI (`UC-14`):** El Afiliado CCI solicita un traspaso parcial o total de cuotas desde un multifondo origen hacia un multifondo destino de su misma cuenta. El Sistema verifica que la cuenta sea CCI, valida límites normativos (`UC-15`) y registra la confirmación. Al cuarto día hábil bursátil (calendario NYSE) siguiente a la confirmación, el Sistema liquida las cuotas al valor cuota vigente de esa fecha (con 6 decimales de precisión).
3. **Control de límites normativos (`UC-15`):** El Gestor de Inversiones / Cumplimiento y el Sistema evalúan operaciones y posiciones de los fondos frente a los límites configurados por emisor y por instrumento financiero; si una operación o posición supera o compromete un límite, el Sistema la bloquea o genera una alerta y registra el evento en auditoría.

## 4) Gestión de Beneficios, Prestaciones CPP, Motor Actuarial y Liquidación de Pensiones.


![Diagrama de Casos de Uso](assets/diagrama_cu_modulo_4.png)

- Actores: Afiliado / Usuario (CCI / CPP), Gestor de Beneficios y Pagos y Motor Actuarial.
- Objetivo: Registrar y validar derechohabientes, tramitar expedientes de pensión por las cuatro causales (retiro anticipado, vejez, fallecimiento e invalidez), administrar subsidios y préstamos exclusivos de cuentas CPP, generar proyecciones comparativas entre retiro programado y renta vitalicia (`UC-19: Consultar proyección retiro programado vs. renta vitalicia`), y emitir liquidaciones mensuales de pensiones con descuentos de ley y trazabilidad completa.

Flujos del Módulo (`UC-16` a `UC-20`):
1. **Registro y validación de derechohabientes (`UC-16`):** El Afiliado registra los datos de sus derechohabientes (cónyuge, hijos menores o con discapacidad). El Gestor de Beneficios y Pagos, con apoyo del Sistema, verifica la documentación y valida cada derechohabiente para dejarlo habilitado en expedientes y cálculos actuariales.
2. **Procesamiento de expedientes de pensión (`UC-17`):** El Gestor de Beneficios y Pagos inicia o gestiona un expediente por retiro anticipado, vejez (jubilación ordinaria), fallecimiento (sobrevivencia: viudez y orfandad) o invalidez. Cuando la causal o el grupo familiar lo requiere, incorpora los derechohabientes validados (`UC-16`). Al avanzar el estado del expediente, el Sistema actualiza su estado y registra fecha, responsable y motivo del cambio.
3. **Subsidios y préstamos exclusivos CPP (`UC-18`):** El Gestor de Beneficios y Pagos tramita solicitudes de subsidio por maternidad, subsidio por incapacidad temporal o préstamos. El Sistema verifica que la cuenta pertenezca al régimen `CPP` (denegando el trámite si es `CCI`) y registra aprobación, condiciones y desembolso.
4. **Proyección retiro programado vs. renta vitalicia (`UC-19`):** El Afiliado o el Gestor de Beneficios y Pagos solicita la proyección comparativa. El Motor Actuarial consulta el saldo, los atributos del afiliado y sus derechohabientes validados, aplica las tablas biométricas oficiales vigentes (por edad y sexo) y tasas de descuento técnico, y presenta la comparación entre Retiro Programado (con recálculo anual) y Renta Vitalicia (Inmediata o Diferida).
5. **Liquidación mensual de pensiones (`UC-20`):** El Gestor de Beneficios y Pagos ejecuta la liquidación mensual de pensiones activas mediante el Motor Actuarial y las tablas biométricas oficiales vigentes. El Sistema calcula el haber bruto, aplica y detalla los descuentos de ley (descuento de salud e impuesto a la renta), determina el monto neto a pagar y genera el registro de auditoría inmutable.

# Matriz de Trazabilidad


| RF / RNF | Requisito (resumen) | HU | UC | Rol / Actor principal |
| --- | --- | --- | --- | --- |
| RF-01 | Registro, autenticación y sesión (CCI, CPP, Empleador) | HU-01 | UC-01, UC-02 | Afiliado / Empleador |
| RF-02 | Recepción y validación de aportes obligatorios (planillas y vínculo laboral) | HU-03 | UC-05 | Empleador (envía) / Gestor de Recaudación y Cobranza (valida) |
| RF-03 | Aportes voluntarios e independientes (CCI / CPP) | HU-04 | UC-06 | Afiliado / Independiente |
| RF-04 | Control y conciliación de mora y rezagos (CCI / CPP) | HU-06 | UC-08, UC-10 | Gestor de Recaudación y Cobranza / Sistema |
| RF-05 | Conversión automática de aportes a cuotas (hasta 5 multifondos CCI / fondo único CPP) | HU-08 | UC-11 | Sistema |
| RF-06 | Deducción de comisiones de administración y prima de seguro colectivo sobre aportes | HU-05 | UC-07 | Analista de Operaciones / Sistema |
| RF-07 | Gestión de traspasos parciales o totales entre multifondos (CCI) | HU-11 | UC-14 | Afiliado (CCI) |
| RF-08 | Cálculo diario del valor cuota al cierre (6 decimales, CCI) | HU-09 | UC-12 | Sistema de Valorización NYSE |
| RF-09 | Administración del fondo único colectivo CPP | HU-10 | UC-13 | Gestor de Fondos CPP |
| RF-10 | Control de límites normativos por emisor e instrumento | HU-12 | UC-15 | Gestor de Inversiones / Cumplimiento |
| RF-11 | Registro y validación de derechohabientes | HU-13 | UC-16 | Afiliado (registra) / Gestor de Beneficios y Pagos (valida) |
| RF-12 | Procesamiento de expedientes de pensión (4 causales) | HU-14 | UC-17 | Gestor de Beneficios y Pagos |
| RF-13 | Subsidios y préstamos exclusivos CPP | HU-15 | UC-18 | Gestor de Beneficios y Pagos |
| RF-14 | Proyección y comparación retiro programado (recálculo anual) vs. renta vitalicia (Inmediata/Diferida) | HU-16 | UC-19 | Afiliado (consulta) / Gestor de Beneficios y Pagos / Motor Actuarial |
| RF-15 | Liquidación mensual de pensiones con descuentos de ley (salud e impuesto a la renta) | HU-17 | UC-20 | Gestor de Beneficios y Pagos / Motor Actuarial |
| RF-16 | Alertas de mora y rezagos (empleadores CCI/CPP e independientes) | HU-07 | UC-09 | Gestor de Recaudación y Cobranza / Sistema |
| RF-17 | Liquidación de traspasos entre multifondos CCI al 4.º día hábil bursátil NYSE siguiente a confirmación | HU-11 | UC-14 | Sistema |
| RF-18 | Sincronización del cierre diario con NYSE | HU-09 | UC-12 | Sistema de Valorización NYSE |
| RF-19 | Procesamiento actuarial con tablas biométricas oficiales y tasas de descuento técnico | HU-16, HU-17 | UC-19, UC-20 | Motor Actuarial |
| RF-20 | Generación de deuda presunta ejecutiva y gestión de cobranza previsional por mora | HU-18 | UC-21 | Gestor de Recaudación y Cobranza / Sistema |
| RNF-03 | Auditoría trazable e inmutable de operaciones | HU-02 | UC-03, UC-04 | Auditor / Administrador (consulta) / Sistema (registra) |

## Trazabilidad de Requisitos No Funcionales (RNF)

| RNF | Requisito no funcional | Cobertura (HU / UC / Alcance) |
| --- | --- | --- |
| RNF-01 | Precisión a 6 decimales del valor cuota | HU-09, HU-11 / UC-12, UC-14 |
| RNF-02 | Tablas biométricas oficiales vigentes (por edad y sexo) en motor actuarial | HU-16, HU-17 / UC-19, UC-20 |
| RNF-03 | Registro de auditoría trazable e inmutable | HU-02 / UC-03, UC-04 |
| RNF-04 | Estructura dividida en capas para facilitar mantenimiento | Transversal a toda la arquitectura del sistema |
| RNF-05 | Modelo RBAC0 para integridad y seguridad | HU-01 / UC-01, UC-02 |

# Seguridad y Control de Calidad

## Decisión arquitectónica sobre RBAC0 y gestión de sesiones (`RF-01`, `RNF-05`, `HU-01`)

- **Patrón de seguridad aplicado:** **Control de Acceso Basado en Roles estático/fijo en la capa de backend (`RBAC0` por roles fijos)**, combinado con **verificación de estado de cuenta persistente (`usuario.estado`)**, **aislamiento estricto de contexto previsional (`CCI` / `CPP` / `EMPLEADOR`)** y **gestión de sesiones/tokens en backend** (tokens firmados o sesiones en caché/memoria de aplicación con capacidad de revocación al cierre).
- **Representación en el MER:** La entidad `usuario` mantiene el atributo `rol` (roles fijos predefinidos del dominio) y añade el atributo `estado` (`activo` | `inactivo` | `bloqueado`), prescindiendo deliberadamente de tablas relacionales de `rol`, `permiso`, `usuario_rol`, `rol_permiso` y `sesion`.
- **Por qué de su uso:**
  1. **Adecuación a un dominio normado y estable:** Los roles del sistema previsional (`Afiliado CCI/CPP`, `Empleador`, `Gestor de Recaudación y Cobranza`, `Analista de Operaciones`, `Gestor de Fondos CPP`, `Gestor de Inversiones / Cumplimiento`, `Gestor de Beneficios y Pagos` y `Auditor / Administrador`) son fijos y responden a segregación de funciones regulatoria, por lo que no requieren administración dinámica de permisos en base de datos.
  2. **Simplicidad y mantenibilidad en capas (`RNF-04`):** Centralizar la matriz `rol → permisos` en el backend (middleware/guards de autorización) evita joins repetitivos por cada petición, mantiene los permisos versionados junto al código y facilita pruebas unitarias y de integración deterministas.
  3. **Integridad operativa y trazabilidad (`UC-02`, `RNF-03`):** El campo `usuario.estado` asegura la validación de sujeto activo en cada autenticación y operación, mientras que las acciones relevantes y cierres de sesión quedan registrados de forma inmutable (*append-only*) en `registro_sistema` (`UC-04`).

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

