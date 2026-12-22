# Descripción y Alcance del Proyecto

Sistema previsional y financiero para administradoras de fondos de jubilación o cajas de previsión profesional que gestionan los aportes obligatorios y voluntarios de trabajadores activos (dependientes e independientes) a lo largo de décadas y calculan las prestaciones de retiro, invalidez y sobrevivencia.

El sistema opera bajo dos regímenes previsionales mutuamente excluyentes por cuenta de afiliado:
- **CCI (Régimen de Capitalización Individual):** Cuentas individuales administradas en hasta cinco multifondos con distinto perfil de riesgo bursátil (desde Conservador en renta fija hasta Agresivo en renta variable).
- **CPP (Régimen de Caja de Previsión Profesional):** Operado mediante un **fondo único colectivo**, con acceso a prestaciones adicionales exclusivas (subsidios por maternidad, incapacidad temporal y préstamos).

## Subsistemas

### 1. Recaudación Mensual y Acreditación en "Cuotas de Fondo"
- Recepción de planillas de cotización de los empleadores (trabajadores dependientes) y aportes obligatorios o voluntarios directos de trabajadores independientes, en cuentas **CCI** o **CPP** según corresponda.
- Identificación y control de **rezagos** (aportes pagados sin identificación clara del trabajador o con inconsistencias de asignación) y de **mora previsional** (generando deuda presunta ejecutiva, gestión de cobranza previsional y emisión de alertas a empleadores y trabajadores independientes).
- Descuento de la comisión de administración y la prima del seguro colectivo de invalidez y fallecimiento.
- Conversión del dinero neto en cuotas de hasta cinco multifondos con distinto perfil de riesgo bursátil (desde Conservador en renta fija hasta Agresivo en renta variable) para **CCI**, o del **fondo único colectivo** para **CPP**.
- Gestión de traspasos parciales o totales entre multifondos **CCI** solicitados por el afiliado, liquidados al valor cuota del **cuarto día hábil bursátil (calendario NYSE) siguiente a la confirmación** (no aplicables al fondo único colectivo CPP).

### 2. Valorización Diaria de Cartera y Límites Regulatorios
- Recálculo diario al cierre del mercado (sincronizado con **NYSE**) del patrimonio neto dividido por el total de cuotas vigentes para obtener el **Valor Cuota** con **seis decimales** de precisión en los multifondos CCI, junto con la administración operativa del fondo único colectivo CPP.
- Verificación de que la composición de activos de los fondos no viole los límites regulatorios de inversión por emisor o instrumento financiero.

### 3. Expedientes de Otorgamiento de Beneficio y Prestaciones CPP
- Procesamiento de expedientes por retiro anticipado, vejez (jubilación ordinaria), invalidez o fallecimiento (pensión de sobrevivencia: viudez y orfandad).
- Consolidación y validación de los derechohabientes (beneficiarios previsionales con derecho a pensión: cónyuge, hijos menores o con discapacidad).
- Asociación de expectativas de vida según **tablas biométricas / de mortalidad oficiales** diferenciadas por sexo y edad.
- Administración de prestaciones exclusivas del régimen **CPP**: subsidios por maternidad, subsidios por incapacidad temporal y préstamos.

### 4. Motor Actuarial y Liquidación de Pensiones
- Comparación de modalidades de pensión mediante el motor actuarial, aplicando las tablas biométricas oficiales y tasas de descuento técnico vigentes:
  - **Retiro Programado:** recalculado anualmente según el saldo remanente en cuotas y la rentabilidad del fondo.
  - **Renta Vitalicia (Inmediata o Diferida):** ofertas calculadas actuarialmente.
- Emisión de liquidaciones mensuales de haberes con sus descuentos de ley (salud e impuesto a la renta).

