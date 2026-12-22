# Modelo Entidad-Relación (MER)

> **Leyenda:**  
> - **EF:** Entidad Fuerte  
> - **ED:** Entidad Débil  
> - **PK:** Clave Primaria (*Primary Key*)  
> - **FK:** Clave Foránea (*Foreign Key*)  
> - **Convención de nombres:** Todas las entidades siguen el estándar `snake_case` en singular.  
> - **Nota de evolución:** La entidad genérica `beneficio` se desagregó en `expediente_pension`, `historial_expediente`, `liquidacion_pension`, `subsidio_cpp` y `prestamo_cpp` para cubrir expedientes, cálculo actuarial, descuentos de ley y prestaciones exclusivas de CPP (`RF-12`, `RF-13`, `RF-15`, `RF-19`, `RNF-02`).

---

## 1. Entidades

### 1. `usuario` (EF)
* **Nota de dominio (`RF-01`, `RNF-05`, `HU-01`, `UC-01`, `UC-02`):** El modelo **RBAC0** y la gestión de sesiones se aplican en la capa de **backend** mediante **roles fijos** (`rol`) y verificación de sujeto activo (`estado`), sin tablas relacionales adicionales de roles, permisos ni sesiones.
* **Clave Primaria (PK):** `id_usuario`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `nombre`, `apellido`, `correo`, `clave_hash`, `rol`, `estado`

### 2. `cuenta_afiliado` (EF)
* **Nota de dominio (`RF-05`, `RF-07`, `HU-08`, `HU-11`):** Cada cuenta pertenece a un único régimen (`CCI` o `CPP`), mutuamente excluyente. La tenencia en cuotas se almacena por fondo en `cuenta_fondo.saldo_cuotas`; el equivalente monetario en CCI se calcula dinámicamente como `SUM(cuenta_fondo.saldo_cuotas * valor_cuota_vigente)`.
* **Clave Primaria (PK):** `id_cuenta_afiliado`
* **Claves Foráneas (FK):**
  * `id_usuario` → `usuario(id_usuario)`
* **Atributos:** `regimen`, `modalidad_laboral`, `cedula`, `fecha_nacimiento`, `sexo`, `estado`

### 3. `cuenta_empleador` (EF)
* **Clave Primaria (PK):** `id_cuenta_empleador`
* **Claves Foráneas (FK):**
  * `id_usuario` → `usuario(id_usuario)`
* **Atributos:** `razon_social`, `rif`, `cedula` *(nullable)*, `estado`

### 4. `relacion_laboral` (ED)
* **Nota de dominio:** Respalda la validación de vínculo laboral vigente en `RF-02` / `HU-03` al procesar planillas de cotización de trabajadores dependientes.
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_cuenta_empleador`, `fecha_ingreso`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_cuenta_empleador` → `cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `fecha_fin` *(nullable)*, `estado`

### 5. `beneficiario_previsional` (ED)
* **Nota de dominio (`RF-11`, `HU-13`, `UC-16`):** Representa a los **derechohabientes** del afiliado descritos en el SRS/HU/CU, incluyendo su documento de identidad y estado de validación.
* **Clave Primaria (PK):** `id_beneficiario`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `documento_identidad`, `nombre`, `parentesco`, `fecha_nacimiento`, `sexo`, `discapacidad`, `estado_validacion`, `fecha_validacion` *(nullable)*

### 6. `registro_sistema` (EF)
* **Nota de dominio (`RNF-03`, `HU-02`, `UC-04`):** Bitácora de auditoría **inmutable (*append-only*)**: solo admite inserciones (`INSERT`), prohibiéndose modificaciones y eliminaciones. Cuando la operación es ejecutada por un proceso automático, `id_usuario` es nulo y `proceso_origen` es obligatorio.
* **Clave Primaria (PK):** `id_registro`
* **Claves Foráneas (FK):**
  * `id_usuario` *(nullable)* → `usuario(id_usuario)`
* **Atributos:** `proceso_origen` *(nullable)*, `contexto`, `tipo_operacion`, `entidad_afectada`, `id_entidad` *(nullable)*, `detalle_cambios`, `resultado`, `fecha`, `hora`

### 7. `planilla_cotizacion` (EF)
* **Clave Primaria (PK):** `id_planilla`
* **Claves Foráneas (FK):**
  * `id_cuenta_empleador` → `cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `periodo`, `fecha_entrega`, `monto_total`, `estado`

### 8. `detalle_planilla` (ED)
* **Clave Primaria (PK):** `id_detalles`
* **Claves Foráneas (FK):**
  * `id_planilla` → `planilla_cotizacion(id_planilla)`
  * `id_cuenta_afiliado` *(nullable)* → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `cedula`, `monto_bruto`, `estado`, `motivo_rechazo` *(nullable)*

### 9. `parametro_deduccion` (EF)
* **Nota de dominio (`RF-06`, `HU-05`, `UC-07`):** Define los porcentajes vigentes de comisión de administración y prima del seguro colectivo de invalidez y fallecimiento por régimen y tipo de aporte.
* **Clave Primaria (PK):** `id_parametro_deduccion`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `regimen`, `tipo_aporte`, `porcentaje_comision`, `porcentaje_seguro`, `fecha_vigencia_inicio`, `fecha_vigencia_fin` *(nullable)*

### 10. `registro_movimiento` (EF)
* **Clave Primaria (PK):** `id_movimiento`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `fecha`, `tipo`, `estado`

### 11. `aporte` (ED)
* **Nota de dominio (`RF-02`, `RF-03`, `RF-06`, `HU-03`..`HU-05`, `RNF-01`):** Admite aportes de planilla dependiente (`id_detalle_planilla` presente) y aportes directos de trabajadores independientes, voluntarios o conciliación de rezagos (`id_detalle_planilla` nulo). `id_usuario` identifica al operador/iniciador y es `nullable` en procesos batch. `valor_cuota_aplicado` y `cuotas_convertidas` operan con precisión de 6 decimales.
* **Clave Primaria (PK):** `id_aporte`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
  * `id_fondo` → `fondo(id_fondo)`
  * `id_detalle_planilla` *(nullable)* → `detalle_planilla(id_detalles)`
  * `id_parametro_deduccion` → `parametro_deduccion(id_parametro_deduccion)`
  * `id_usuario` *(nullable)* → `usuario(id_usuario)`
* **Atributos:** `modalidad_origen`, `tipo`, `periodo`, `fecha_recepcion`, `monto_bruto`, `monto_comision`, `monto_seguro`, `monto_mora`, `monto_neto`, `valor_cuota_aplicado`, `cuotas_convertidas`

### 12. `rezago` (EF)
* **Nota de dominio (`RF-04`, `HU-06`, `UC-08`, `UC-10`):** Permite registrar aportes recibidos sin afiliado identificado (tanto dentro de `detalle_planilla` como pagos externos fuera de planilla) hasta su conciliación.
* **Clave Primaria (PK):** `id_rezago`
* **Claves Foráneas (FK):**
  * `id_detalle_planilla` *(nullable)* → `detalle_planilla(id_detalles)`
  * `id_aporte_conciliado` *(nullable)* → `aporte(id_aporte)`
* **Atributos:** `regimen_reportado` *(nullable)*, `cedula_reportada` *(nullable)*, `periodo`, `monto`, `fecha_recepcion`, `motivo`, `estado`

### 13. `mora_previsional` (EF)
* **Nota de dominio (`RF-04`, `RF-20`, `HU-06`, `HU-18`):** Registra obligaciones de cotización vencidas e impagas para empleadores (dependientes) o afiliados independientes en CCI y CPP.
* **Clave Primaria (PK):** `id_mora`
* **Claves Foráneas (FK):**
  * `id_cuenta_empleador` *(nullable)* → `cuenta_empleador(id_cuenta_empleador)`
  * `id_cuenta_afiliado` *(nullable)* → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_planilla` *(nullable)* → `planilla_cotizacion(id_planilla)`
* **Atributos:** `regimen`, `periodo`, `monto_adeudado`, `fecha_vencimiento`, `fecha_deteccion`, `estado`

### 14. `deuda_presunta` (ED)
* **Nota de dominio (`RF-20`, `HU-18`, `UC-21`):** Respalda la determinación de deuda presunta ejecutiva, intereses/recargos y gestión de cobranza previsional.
* **Clave Primaria (PK):** `id_deuda_presunta`
* **Claves Foráneas (FK):**
  * `id_mora` → `mora_previsional(id_mora)`
* **Atributos:** `numero_resolucion`, `monto_base`, `intereses_recargos`, `monto_total`, `etapa_cobranza`, `fecha_generacion`, `fecha_actualizacion`

### 15. `alerta_previsional` (ED)
* **Nota de dominio (`RF-16`, `HU-07`, `UC-09`):** Registra las alertas de mora o rezagos emitidas hacia empleadores o trabajadores independientes.
* **Clave Primaria (PK):** `id_alerta`
* **Claves Foráneas (FK):**
  * `id_mora` *(nullable)* → `mora_previsional(id_mora)`
  * `id_rezago` *(nullable)* → `rezago(id_rezago)`
  * `id_cuenta_empleador` *(nullable)* → `cuenta_empleador(id_cuenta_empleador)`
  * `id_cuenta_afiliado` *(nullable)* → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `tipo_alerta`, `periodo`, `monto`, `fecha_envio`, `estado`

### 16. `fondo` (EF)
* **Clave Primaria (PK):** `id_fondo`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `codigo`, `tipo_regimen`, `perfil_riesgo`

### 17. `cuenta_fondo` (ED / Tabla intermedia N:M)
* **Nota de dominio (`RF-05`, `RF-07`, `HU-08`, `HU-11`, `UC-11`, `UC-14`):** Almacena el saldo de cuotas por cada multifondo CCI (hasta cinco) o en el fondo único colectivo CPP, habilitando traspasos parciales o totales entre multifondos CCI.
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_fondo`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_fondo` → `fondo(id_fondo)`
* **Atributos:** `saldo_cuotas` *(precisión 6 decimales)*, `fecha_ultima_actualizacion`

### 18. `historial_cuota` (ED)
* **Nota de dominio (`RF-08`, `RF-18`, `RNF-01`, `HU-09`, `UC-12`):** Registra el cierre diario sincronizado con NYSE; `valor_cuota = patrimonio_total / total_cuotas_vigentes` con precisión de 6 decimales.
* **Clave Primaria (PK):** `id_historial_cuota`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondo(id_fondo)`
* **Atributos:** `fecha_cierre`, `hora_cierre`, `patrimonio_total`, `total_cuotas_vigentes`, `valor_cuota`

### 19. `traspaso_cuota` (ED)
* **Nota de dominio (`RF-07`, `RF-17`, `HU-11`, `UC-14`):** Soporta traspasos parciales o totales entre multifondos CCI, liquidados al valor cuota del cuarto día hábil bursátil (calendario NYSE) siguiente a la confirmación.
* **Clave Primaria (PK):** `id_traspaso`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
  * `id_fondo_origen` → `fondo(id_fondo)`
  * `id_fondo_destino` → `fondo(id_fondo)`
  * `id_historial_cuota_origen` *(nullable)* → `historial_cuota(id_historial_cuota)`
  * `id_historial_cuota_destino` *(nullable)* → `historial_cuota(id_historial_cuota)`
* **Atributos:** `tipo_traspaso`, `fecha_solicitud`, `fecha_confirmacion`, `fecha_liquidacion_estimada`, `fecha_liquidacion_real` *(nullable)*, `cuotas_origen`, `valor_cuota_origen` *(nullable)*, `monto_liquidado` *(nullable)*, `valor_cuota_destino` *(nullable)*, `cuotas_destino` *(nullable)*, `estado`

### 20. `emisor` (EF)
* **Clave Primaria (PK):** `id_emisor`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `nombre`, `identificador_fiscal`, `sector`, `calificacion_riesgo`

### 21. `instrumento_financiero` (ED)
* **Clave Primaria (PK):** `id_instrumento`
* **Claves Foráneas (FK):**
  * `id_emisor` → `emisor(id_emisor)`
* **Atributos:** `codigo_nemotecnico`, `nombre`, `tipo_instrumento`, `moneda`

### 22. `posicion_fondo` (ED)
* **Nota de dominio (`RF-08`, `RF-10`, `HU-09`, `HU-12`, `UC-12`, `UC-15`):** Registra la composición de cartera de cada fondo por instrumento financiero para calcular `patrimonio_total` y verificar límites regulatorios.
* **Clave Primaria (PK):** `id_posicion`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondo(id_fondo)`
  * `id_instrumento` → `instrumento_financiero(id_instrumento)`
* **Atributos:** `fecha_valorizacion`, `cantidad_titulos`, `precio_mercado`, `valor_mercado_total`

### 23. `limite_normativo` (EF)
* **Nota de dominio (`RF-10`, `HU-12`, `UC-15`):** Permite configurar límites máximos de exposición por emisor (`id_emisor`) o por tipo de instrumento (`tipo_instrumento`) para cada fondo.
* **Clave Primaria (PK):** `id_limite`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondo(id_fondo)`
  * `id_emisor` *(nullable)* → `emisor(id_emisor)`
* **Atributos:** `tipo_limite`, `tipo_instrumento` *(nullable)*, `porcentaje_maximo`, `fecha_vigencia`

### 24. `incumplimiento_limite` (ED)
* **Clave Primaria (PK):** `id_incumplimiento`
* **Claves Foráneas (FK):**
  * `id_limite` → `limite_normativo(id_limite)`
  * `id_fondo` → `fondo(id_fondo)`
  * `id_instrumento` *(nullable)* → `instrumento_financiero(id_instrumento)`
* **Atributos:** `fecha_deteccion`, `porcentaje_observado`, `accion_tomada`, `estado`

### 25. `expediente_pension` (EF)
* **Nota de dominio (`RF-12`, `HU-14`, `UC-17`):** Gestiona las cuatro causales (`retiro_anticipado`, `vejez`, `invalidez`, `fallecimiento`) y su modalidad otorgada.
* **Clave Primaria (PK):** `id_expediente`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `causal`, `modalidad_otorgada` *(nullable)*, `estado`, `fecha_solicitud`, `fecha_resolucion` *(nullable)*

### 26. `historial_expediente` (ED)
* **Nota de dominio (`HU-14`, `UC-17`):** Registra cada cambio de estado del expediente con fecha, usuario responsable y motivo.
* **Clave Primaria (PK):** `id_historial_expediente`
* **Claves Foráneas (FK):**
  * `id_expediente` → `expediente_pension(id_expediente)`
  * `id_usuario` → `usuario(id_usuario)`
* **Atributos:** `estado_anterior`, `estado_nuevo`, `motivo`, `fecha_cambio`

### 27. `expediente_beneficiario` (ED / Tabla intermedia N:M)
* **Nota de dominio (`RF-11`, `RF-12`, `HU-13`, `UC-16`, `UC-17`):** Asocia los derechohabientes validados (`beneficiario_previsional`) con el expediente de pensión y su porcentaje asignado en casos de sobrevivencia.
* **Clave Primaria Compuesta (PK):** `id_expediente`, `id_beneficiario`
* **Claves Foráneas (FK):**
  * `id_expediente` → `expediente_pension(id_expediente)`
  * `id_beneficiario` → `beneficiario_previsional(id_beneficiario)`
* **Atributos:** `porcentaje_pension`, `estado_en_expediente`

### 28. `tabla_biometrica` (EF)
* **Nota de dominio (`RF-19`, `RNF-02`, `HU-16`, `HU-17`):** Tablas biométricas / de mortalidad oficiales vigentes diferenciadas por edad y sexo.
* **Clave Primaria (PK):** `id_tabla_biometrica`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `codigo_tabla`, `edad`, `sexo`, `expectativa_vida`, `tasa_mortalidad`, `fecha_vigencia_inicio`, `fecha_vigencia_fin` *(nullable)*

### 29. `tasa_descuento_tecnico` (EF)
* **Clave Primaria (PK):** `id_tasa_descuento`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `modalidad`, `tasa_anual`, `fecha_vigencia_inicio`, `fecha_vigencia_fin` *(nullable)*

### 30. `proyeccion_pension` (ED)
* **Nota de dominio (`RF-14`, `RF-19`, `HU-16`, `UC-19`):** Almacena las simulaciones comparativas entre Retiro Programado (con recálculo anual) y Renta Vitalicia (Inmediata o Diferida).
* **Clave Primaria (PK):** `id_proyeccion`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_expediente` *(nullable)* → `expediente_pension(id_expediente)`
  * `id_tabla_biometrica` → `tabla_biometrica(id_tabla_biometrica)`
  * `id_tasa_descuento` → `tasa_descuento_tecnico(id_tasa_descuento)`
* **Atributos:** `modalidad`, `anio_calculo`, `saldo_base`, `capital_necesario`, `pension_mensual_proyectada`, `fecha_calculo`

### 31. `liquidacion_pension` (ED)
* **Nota de dominio (`RF-15`, `RF-19`, `HU-17`, `UC-20`):** Emisión mensual de haberes con desglose de descuentos de ley. En pensiones de sobrevivencia, `id_beneficiario` identifica al derechohabiente receptor del pago.
* **Clave Primaria (PK):** `id_liquidacion`
* **Claves Foráneas (FK):**
  * `id_expediente` → `expediente_pension(id_expediente)`
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
  * `id_beneficiario` *(nullable)* → `beneficiario_previsional(id_beneficiario)`
  * `id_tabla_biometrica` → `tabla_biometrica(id_tabla_biometrica)`
  * `id_tasa_descuento` → `tasa_descuento_tecnico(id_tasa_descuento)`
* **Atributos:** `periodo`, `fecha_liquidacion`, `monto_bruto`, `descuento_salud`, `impuesto_renta`, `otros_descuentos`, `monto_neto`, `estado`

### 32. `subsidio_cpp` (ED)
* **Nota de dominio (`RF-13`, `HU-15`, `UC-18`):** Prestación exclusiva de cuentas con régimen `CPP` (maternidad o incapacidad temporal).
* **Clave Primaria (PK):** `id_subsidio`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_movimiento` *(nullable)* → `registro_movimiento(id_movimiento)`
* **Atributos:** `tipo_subsidio`, `fecha_solicitud`, `fecha_inicio`, `fecha_fin`, `monto_aprobado`, `estado`

### 33. `prestamo_cpp` (ED)
* **Nota de dominio (`RF-13`, `HU-15`, `UC-18`):** Prestación exclusiva de cuentas con régimen `CPP`.
* **Clave Primaria (PK):** `id_prestamo`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_movimiento` *(nullable)* → `registro_movimiento(id_movimiento)`
* **Atributos:** `monto_capital`, `tasa_interes`, `plazo_meses`, `cuota_mensual`, `saldo_pendiente`, `fecha_otorgamiento`, `estado`

---

## 2. Relaciones

| Entidad Origen | Cardinalidad | Entidad Destino | Rol / Nota |
| :--- | :---: | :--- | :--- |
| `usuario` | `1` — `0..1` | `cuenta_afiliado` | Un usuario puede tener una cuenta de afiliado |
| `usuario` | `1` — `0..1` | `cuenta_empleador` | Un usuario puede tener una cuenta de empleador |
| `usuario` | `0..1` — `0..N` | `aporte` | Usuario operador/iniciador del registro de aporte (FK opcional para procesos automáticos) |
| `usuario` | `0..1` — `0..N` | `registro_sistema` | Registro de auditoría/eventos (FK opcional cuando actúa un proceso automático) |
| `usuario` | `1` — `0..N` | `historial_expediente` | Usuario responsable del cambio de estado en el expediente |
| `cuenta_afiliado` | `1` — `0..N` | `relacion_laboral` | Historial laboral del afiliado |
| `cuenta_empleador` | `1` — `0..N` | `relacion_laboral` | Historial laboral del empleador |
| `cuenta_empleador` | `1` — `0..N` | `planilla_cotizacion` | Planillas presentadas por el empleador |
| `planilla_cotizacion` | `1` — `1..N` | `detalle_planilla` | Líneas de detalle de la planilla |
| `cuenta_afiliado` | `0..1` — `0..N` | `detalle_planilla` | Afiliado asociado al detalle (FK opcional para rezagos o líneas no identificadas) |
| `cuenta_afiliado` | `1` — `0..N` | `beneficiario_previsional` | Derechohabientes registrados por el afiliado |
| `cuenta_afiliado` | `1` — `0..N` | `registro_movimiento` | Movimientos financieros asociados a la cuenta |
| `registro_movimiento` | `1` — `0..1` | `aporte` | Especialización de movimiento de aporte |
| `registro_movimiento` | `1` — `0..1` | `traspaso_cuota` | Especialización de movimiento de traspaso |
| `registro_movimiento` | `1` — `0..1` | `liquidacion_pension` | Especialización de pago de liquidación mensual de pensión |
| `registro_movimiento` | `0..1` — `0..1` | `subsidio_cpp` | Desembolso financiero de subsidio CPP (asignado al aprobar/pagar) |
| `registro_movimiento` | `0..1` — `0..1` | `prestamo_cpp` | Desembolso financiero de préstamo CPP (asignado al otorgar/desembolsar) |
| `fondo` | `1` — `0..N` | `aporte` | Fondo en el que se acredita/convierte el aporte |
| `detalle_planilla` | `0..1` — `0..1` | `aporte` | Línea de planilla origen del aporte (nula para independientes/voluntarios/rezagos externos) |
| `parametro_deduccion` | `1` — `0..N` | `aporte` | Regla de comisión y prima de seguro aplicada al aporte |
| `detalle_planilla` | `0..1` — `0..1` | `rezago` | Línea observada en planilla que origina el rezago (opcional) |
| `aporte` | `0..1` — `0..1` | `rezago` | Aporte resultante tras conciliar el rezago |
| `cuenta_empleador` | `0..1` — `0..N` | `mora_previsional` | Mora atribuida al empleador |
| `cuenta_afiliado` | `0..1` — `0..N` | `mora_previsional` | Mora atribuida al afiliado / trabajador independiente |
| `planilla_cotizacion` | `0..1` — `0..N` | `mora_previsional` | Planilla asociada a la mora (opcional) |
| `mora_previsional` | `1` — `0..1` | `deuda_presunta` | Deuda presunta ejecutiva generada por mora persistente |
| `mora_previsional` | `0..1` — `0..N` | `alerta_previsional` | Alertas generadas por mora |
| `rezago` | `0..1` — `0..N` | `alerta_previsional` | Alertas generadas por rezagos |
| `cuenta_empleador` | `0..1` — `0..N` | `alerta_previsional` | Destinatario empleador de la alerta |
| `cuenta_afiliado` | `0..1` — `0..N` | `alerta_previsional` | Destinatario afiliado independiente de la alerta |
| `cuenta_afiliado` | `1` — `0..N` | `cuenta_fondo` | Relación N:M con `fondo` (saldo en cuotas por fondo) |
| `fondo` | `1` — `0..N` | `cuenta_fondo` | Relación N:M con `cuenta_afiliado` |
| `fondo` | `1` — `0..N` | `historial_cuota` | Evolución histórica del valor cuota del fondo |
| `fondo` | `1` — `0..N` | `traspaso_cuota` | Rol: `fondo_origen` |
| `fondo` | `1` — `0..N` | `traspaso_cuota` | Rol: `fondo_destino` |
| `historial_cuota` | `0..1` — `0..N` | `traspaso_cuota` | Valor cuota NYSE aplicado en origen al 4.º día hábil |
| `historial_cuota` | `0..1` — `0..N` | `traspaso_cuota` | Valor cuota NYSE aplicado en destino al 4.º día hábil |
| `emisor` | `1` — `0..N` | `instrumento_financiero` | Instrumentos emitidos por el emisor |
| `fondo` | `1` — `0..N` | `posicion_fondo` | Posiciones de cartera del fondo |
| `instrumento_financiero` | `1` — `0..N` | `posicion_fondo` | Instrumento mantenido en cartera |
| `fondo` | `1` — `0..N` | `limite_normativo` | Límites regulatorios aplicables al fondo |
| `emisor` | `0..1` — `0..N` | `limite_normativo` | Emisor regulado cuando el límite es por emisor |
| `limite_normativo` | `1` — `0..N` | `incumplimiento_limite` | Alertas o bloqueos por exceso de límite |
| `fondo` | `1` — `0..N` | `incumplimiento_limite` | Fondo evaluado en el incumplimiento |
| `instrumento_financiero` | `0..1` — `0..N` | `incumplimiento_limite` | Instrumento involucrado (opcional) |
| `cuenta_afiliado` | `1` — `0..N` | `expediente_pension` | Expedientes de pensión del afiliado |
| `expediente_pension` | `1` — `1..N` | `historial_expediente` | Bitácora de cambios de estado del expediente |
| `expediente_pension` | `1` — `0..N` | `expediente_beneficiario` | Derechohabientes asociados al expediente |
| `beneficiario_previsional` | `1` — `0..N` | `expediente_beneficiario` | Participación del derechohabiente en expedientes |
| `cuenta_afiliado` | `1` — `0..N` | `proyeccion_pension` | Proyecciones actuariales generadas para el afiliado |
| `expediente_pension` | `0..1` — `0..N` | `proyeccion_pension` | Expediente vinculado a la proyección (opcional) |
| `tabla_biometrica` | `1` — `0..N` | `proyeccion_pension` | Tabla biométrica oficial utilizada en la proyección |
| `tasa_descuento_tecnico` | `1` — `0..N` | `proyeccion_pension` | Tasa de descuento técnico aplicada |
| `expediente_pension` | `1` — `0..N` | `liquidacion_pension` | Liquidaciones mensuales del expediente otorgado |
| `beneficiario_previsional` | `0..1` — `0..N` | `liquidacion_pension` | Derechohabiente receptor en pensiones de sobrevivencia |
| `tabla_biometrica` | `1` — `0..N` | `liquidacion_pension` | Tabla biométrica aplicada en la liquidación |
| `tasa_descuento_tecnico` | `1` — `0..N` | `liquidacion_pension` | Tasa de descuento técnico aplicada |
| `cuenta_afiliado` | `1` — `0..N` | `subsidio_cpp` | Subsidios por maternidad o incapacidad temporal (solo CPP) |
| `cuenta_afiliado` | `1` — `0..N` | `prestamo_cpp` | Préstamos otorgados (solo CPP) |

---

## 3. Diagrama Entidad-Relación (Mermaid.js)

```mermaid
erDiagram
    usuario {
        int id_usuario PK
        string nombre
        string apellido
        string correo
        string clave_hash
        string rol
        string estado
    }

    cuenta_afiliado {
        int id_cuenta_afiliado PK
        int id_usuario FK
        string regimen
        string modalidad_laboral
        string cedula
        date fecha_nacimiento
        string sexo
        string estado
    }

    cuenta_empleador {
        int id_cuenta_empleador PK
        int id_usuario FK
        string razon_social
        string rif
        string cedula
        string estado
    }

    relacion_laboral {
        int id_cuenta_afiliado PK, FK
        int id_cuenta_empleador PK, FK
        date fecha_ingreso PK
        date fecha_fin
        string estado
    }

    beneficiario_previsional {
        int id_beneficiario PK
        int id_cuenta_afiliado FK
        string documento_identidad
        string nombre
        string parentesco
        date fecha_nacimiento
        string sexo
        boolean discapacidad
        string estado_validacion
        date fecha_validacion
    }

    registro_sistema {
        int id_registro PK
        int id_usuario FK
        string proceso_origen
        string contexto
        string tipo_operacion
        string entidad_afectada
        string id_entidad
        text detalle_cambios
        string resultado
        date fecha
        time hora
    }

    planilla_cotizacion {
        int id_planilla PK
        int id_cuenta_empleador FK
        string periodo
        date fecha_entrega
        decimal monto_total
        string estado
    }

    detalle_planilla {
        int id_detalles PK
        int id_planilla FK
        int id_cuenta_afiliado FK
        string cedula
        decimal monto_bruto
        string estado
        string motivo_rechazo
    }

    parametro_deduccion {
        int id_parametro_deduccion PK
        string regimen
        string tipo_aporte
        decimal porcentaje_comision
        decimal porcentaje_seguro
        date fecha_vigencia_inicio
        date fecha_vigencia_fin
    }

    registro_movimiento {
        int id_movimiento PK
        int id_cuenta_afiliado FK
        datetime fecha
        string tipo
        string estado
    }

    aporte {
        int id_aporte PK
        int id_movimiento FK
        int id_fondo FK
        int id_detalle_planilla FK
        int id_parametro_deduccion FK
        int id_usuario FK
        string modalidad_origen
        string tipo
        string periodo
        date fecha_recepcion
        decimal monto_bruto
        decimal monto_comision
        decimal monto_seguro
        decimal monto_mora
        decimal monto_neto
        decimal valor_cuota_aplicado
        decimal cuotas_convertidas
    }

    rezago {
        int id_rezago PK
        int id_detalle_planilla FK
        int id_aporte_conciliado FK
        string regimen_reportado
        string cedula_reportada
        string periodo
        decimal monto
        date fecha_recepcion
        string motivo
        string estado
    }

    mora_previsional {
        int id_mora PK
        int id_cuenta_empleador FK
        int id_cuenta_afiliado FK
        int id_planilla FK
        string regimen
        string periodo
        decimal monto_adeudado
        date fecha_vencimiento
        date fecha_deteccion
        string estado
    }

    deuda_presunta {
        int id_deuda_presunta PK
        int id_mora FK
        string numero_resolucion
        decimal monto_base
        decimal intereses_recargos
        decimal monto_total
        string etapa_cobranza
        date fecha_generacion
        date fecha_actualizacion
    }

    alerta_previsional {
        int id_alerta PK
        int id_mora FK
        int id_rezago FK
        int id_cuenta_empleador FK
        int id_cuenta_afiliado FK
        string tipo_alerta
        string periodo
        decimal monto
        datetime fecha_envio
        string estado
    }

    fondo {
        int id_fondo PK
        string codigo
        string tipo_regimen
        string perfil_riesgo
    }

    cuenta_fondo {
        int id_cuenta_afiliado PK, FK
        int id_fondo PK, FK
        decimal saldo_cuotas
        datetime fecha_ultima_actualizacion
    }

    historial_cuota {
        int id_historial_cuota PK
        int id_fondo FK
        date fecha_cierre
        time hora_cierre
        decimal patrimonio_total
        decimal total_cuotas_vigentes
        decimal valor_cuota
    }

    traspaso_cuota {
        int id_traspaso PK
        int id_movimiento FK
        int id_fondo_origen FK
        int id_fondo_destino FK
        int id_historial_cuota_origen FK
        int id_historial_cuota_destino FK
        string tipo_traspaso
        datetime fecha_solicitud
        datetime fecha_confirmacion
        date fecha_liquidacion_estimada
        date fecha_liquidacion_real
        decimal cuotas_origen
        decimal valor_cuota_origen
        decimal monto_liquidado
        decimal valor_cuota_destino
        decimal cuotas_destino
        string estado
    }

    emisor {
        int id_emisor PK
        string nombre
        string identificador_fiscal
        string sector
        string calificacion_riesgo
    }

    instrumento_financiero {
        int id_instrumento PK
        int id_emisor FK
        string codigo_nemotecnico
        string nombre
        string tipo_instrumento
        string moneda
    }

    posicion_fondo {
        int id_posicion PK
        int id_fondo FK
        int id_instrumento FK
        date fecha_valorizacion
        decimal cantidad_titulos
        decimal precio_mercado
        decimal valor_mercado_total
    }

    limite_normativo {
        int id_limite PK
        int id_fondo FK
        int id_emisor FK
        string tipo_limite
        string tipo_instrumento
        decimal porcentaje_maximo
        date fecha_vigencia
    }

    incumplimiento_limite {
        int id_incumplimiento PK
        int id_limite FK
        int id_fondo FK
        int id_instrumento FK
        datetime fecha_deteccion
        decimal porcentaje_observado
        string accion_tomada
        string estado
    }

    expediente_pension {
        int id_expediente PK
        int id_cuenta_afiliado FK
        string causal
        string modalidad_otorgada
        string estado
        date fecha_solicitud
        date fecha_resolucion
    }

    historial_expediente {
        int id_historial_expediente PK
        int id_expediente FK
        int id_usuario FK
        string estado_anterior
        string estado_nuevo
        string motivo
        datetime fecha_cambio
    }

    expediente_beneficiario {
        int id_expediente PK, FK
        int id_beneficiario PK, FK
        decimal porcentaje_pension
        string estado_en_expediente
    }

    tabla_biometrica {
        int id_tabla_biometrica PK
        string codigo_tabla
        int edad
        string sexo
        decimal expectativa_vida
        decimal tasa_mortalidad
        date fecha_vigencia_inicio
        date fecha_vigencia_fin
    }

    tasa_descuento_tecnico {
        int id_tasa_descuento PK
        string modalidad
        decimal tasa_anual
        date fecha_vigencia_inicio
        date fecha_vigencia_fin
    }

    proyeccion_pension {
        int id_proyeccion PK
        int id_cuenta_afiliado FK
        int id_expediente FK
        int id_tabla_biometrica FK
        int id_tasa_descuento FK
        string modalidad
        int anio_calculo
        decimal saldo_base
        decimal capital_necesario
        decimal pension_mensual_proyectada
        datetime fecha_calculo
    }

    liquidacion_pension {
        int id_liquidacion PK
        int id_expediente FK
        int id_movimiento FK
        int id_beneficiario FK
        int id_tabla_biometrica FK
        int id_tasa_descuento FK
        string periodo
        date fecha_liquidacion
        decimal monto_bruto
        decimal descuento_salud
        decimal impuesto_renta
        decimal otros_descuentos
        decimal monto_neto
        string estado
    }

    subsidio_cpp {
        int id_subsidio PK
        int id_cuenta_afiliado FK
        int id_movimiento FK
        string tipo_subsidio
        date fecha_solicitud
        date fecha_inicio
        date fecha_fin
        decimal monto_aprobado
        string estado
    }

    prestamo_cpp {
        int id_prestamo PK
        int id_cuenta_afiliado FK
        int id_movimiento FK
        decimal monto_capital
        decimal tasa_interes
        int plazo_meses
        decimal cuota_mensual
        decimal saldo_pendiente
        date fecha_otorgamiento
        string estado
    }

    usuario ||--o| cuenta_afiliado : "posee"
    usuario ||--o| cuenta_empleador : "posee"
    usuario |o--o{ aporte : "opera"
    usuario |o--o{ registro_sistema : "genera"
    usuario ||--o{ historial_expediente : "aprueba_o_registra"

    cuenta_afiliado ||--o{ relacion_laboral : "tiene"
    cuenta_empleador ||--o{ relacion_laboral : "tiene"
    cuenta_empleador ||--o{ planilla_cotizacion : "presenta"
    planilla_cotizacion ||--|{ detalle_planilla : "contiene"
    cuenta_afiliado |o--o{ detalle_planilla : "asocia"
    cuenta_afiliado ||--o{ beneficiario_previsional : "registra"
    cuenta_afiliado ||--o{ registro_movimiento : "registra"

    registro_movimiento ||--o| aporte : "detalla"
    registro_movimiento ||--o| traspaso_cuota : "detalla"
    registro_movimiento ||--o| liquidacion_pension : "paga"
    registro_movimiento |o--o| subsidio_cpp : "desembolsa"
    registro_movimiento |o--o| prestamo_cpp : "desembolsa"

    fondo ||--o{ aporte : "acredita"
    detalle_planilla |o--o| aporte : "origina"
    parametro_deduccion ||--o{ aporte : "aplica"
    detalle_planilla |o--o| rezago : "deriva"
    aporte |o--o| rezago : "concilia"

    cuenta_empleador |o--o{ mora_previsional : "adeuda"
    cuenta_afiliado |o--o{ mora_previsional : "adeuda"
    planilla_cotizacion |o--o{ mora_previsional : "origina"
    mora_previsional ||--o| deuda_presunta : "genera"
    mora_previsional |o--o{ alerta_previsional : "notifica"
    rezago |o--o{ alerta_previsional : "notifica"
    cuenta_empleador |o--o{ alerta_previsional : "recibe"
    cuenta_afiliado |o--o{ alerta_previsional : "recibe"

    cuenta_afiliado ||--o{ cuenta_fondo : "mantiene"
    fondo ||--o{ cuenta_fondo : "participa"
    fondo ||--o{ historial_cuota : "valoriza"
    fondo ||--o{ traspaso_cuota : "fondo_origen"
    fondo ||--o{ traspaso_cuota : "fondo_destino"
    historial_cuota |o--o{ traspaso_cuota : "cuota_origen"
    historial_cuota |o--o{ traspaso_cuota : "cuota_destino"

    emisor ||--o{ instrumento_financiero : "emite"
    fondo ||--o{ posicion_fondo : "invierte"
    instrumento_financiero ||--o{ posicion_fondo : "compone"
    fondo ||--o{ limite_normativo : "regula"
    emisor |o--o{ limite_normativo : "acota"
    limite_normativo ||--o{ incumplimiento_limite : "detecta"
    fondo ||--o{ incumplimiento_limite : "incumple"
    instrumento_financiero |o--o{ incumplimiento_limite : "afecta"

    cuenta_afiliado ||--o{ expediente_pension : "tramita"
    expediente_pension ||--|{ historial_expediente : "audita"
    expediente_pension ||--o{ expediente_beneficiario : "incluye"
    beneficiario_previsional ||--o{ expediente_beneficiario : "participa"

    cuenta_afiliado ||--o{ proyeccion_pension : "simula"
    expediente_pension |o--o{ proyeccion_pension : "respalda"
    tabla_biometrica ||--o{ proyeccion_pension : "parametriza"
    tasa_descuento_tecnico ||--o{ proyeccion_pension : "descuenta"

    expediente_pension ||--o{ liquidacion_pension : "liquida"
    beneficiario_previsional |o--o{ liquidacion_pension : "percibe"
    tabla_biometrica ||--o{ liquidacion_pension : "parametriza"
    tasa_descuento_tecnico ||--o{ liquidacion_pension : "descuenta"

    cuenta_afiliado ||--o{ subsidio_cpp : "solicita"
    cuenta_afiliado ||--o{ prestamo_cpp : "solicita"
```
