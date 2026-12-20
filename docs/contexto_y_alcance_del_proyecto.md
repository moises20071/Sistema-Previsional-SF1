# Descripción y Alcance del Proyecto

Sistema previsional y financiero para administradoras de fondos de jubilación o cajas de previsión profesional que gestionan los aportes obligatorios y voluntarios de trabajadores activos a lo largo de décadas y calculan las prestaciones de retiro, invalidez y sobrevivencia.

## Subsistemas

### 1. Recaudación Mensual y Acreditación en "Cuotas de Fondo"
- Recepción de planillas de cotización de los empleadores y acreditación en cuentas individuales convertidas a "Cuotas de Fondo".
- Identificación de **rezagos** (aportes pagados sin identificación clara del trabajador) y empleadores en **mora previsional** (creando deuda presunta ejecutiva).
- Descuento de la comisión de administración y la prima del seguro colectivo de invalidez y fallecimiento.
- Conversión del dinero neto en cuotas de hasta cinco multifondos con distinto perfil de riesgo bursátil (desde Conservador en renta fija hasta Agresivo en renta variable).
- Gestión de traspasos parciales entre fondos solicitados por el afiliado, liquidados al valor cuota del **cuarto día hábil siguiente**.

### 2. Valorización Diaria de Cartera y Límites Regulatorios
- Recálculo diario al cierre del mercado del patrimonio neto dividido por el total de cuotas vigentes para obtener el **Valor Cuota** con **seis decimales** de precisión.
- Verificación de que la composición de activos de cada multifondo no viole los límites regulatorios de inversión por emisor o instrumento.

### 3. Expedientes de Otorgamiento de Beneficio
- Procesamiento de expedientes por retiro anticipado, vejez (jubilación ordinaria), invalidez o fallecimiento (pensión de sobrevivencia: viudez y orfandad).
- Consolidación de los derechohabientes (beneficiarios previsionales con derecho a pensión: cónyuge, hijos menores o con discapacidad).
- Asociación de expectativas de vida según **tablas de mortalidad oficiales** diferenciadas por sexo y edad.

### 4. Motor Actuarial y Liquidación de Pensiones
- Comparación de modalidades de pensión:
  - **Retiro Programado:** recalculado anualmente según el saldo remanente en cuotas y la rentabilidad del fondo.
  - **Renta Vitalicia (Inmediata o Diferida):** ofertas calculadas actuarialmente.
- Emisión de liquidaciones mensuales de haberes con sus descuentos de salud e impuesto a la renta.

## Desafío y Valor en Ingeniería del Software
- Contabilidad dual en moneda corriente y en "Unidades de Cuota" de valor fluctuante diario con precisión de seis decimales.
- Motor matemático actuarial para el cálculo de capitales necesarios y rentas vitalicias basadas en tablas biométricas de mortalidad y tasas de descuento técnico.
- Gestión de cobranza previsional por mora patronal.