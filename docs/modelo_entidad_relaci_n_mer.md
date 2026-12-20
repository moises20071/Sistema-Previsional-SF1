# Modelo Entidad-Relación (MER)

> **Leyenda:**  
> - **EF:** Entidad Fuerte  
> - **ED:** Entidad Débil  
> - **PK:** Clave Primaria (*Primary Key*)  
> - **FK:** Clave Foránea (*Foreign Key*)  
> - **Convención de nombres:** Todas las entidades siguen el estándar `snake_case` en singular.  

---

## 1. Entidades

### 1. `usuario` (EF)
* **Nota de dominio:** El atributo escalar `rol` y el contexto de sesión (`CCI`, `CPP`, `EMPLEADOR`) actúan como control de acceso inicial hasta su normalización mediante el modelo RBAC0 (`[ALTA-06]`).
* **Clave Primaria (PK):** `id_usuario`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `nombre`, `apellido`, `correo`, `clave_hash`, `rol`

### 2. `cuenta_afiliado` (EF)
* **Nota de dominio:** Cada cuenta pertenece a un único régimen (`CCI` o `CPP`), mutuamente excluyente; el equivalente monetario en CCI se calcula dinámicamente como `saldo_cuotas * valor_cuota_vigente`.
* **Clave Primaria (PK):** `id_cuenta_afiliado`
* **Claves Foráneas (FK):**
  * `id_usuario` → `usuario(id_usuario)`
* **Atributos:** `regimen`, `saldo_cuotas`, `cedula`, `fecha_nacimiento`, `sexo`

### 3. `cuenta_empleador` (EF)
* **Clave Primaria (PK):** `id_cuenta_empleador`
* **Claves Foráneas (FK):**
  * `id_usuario` → `usuario(id_usuario)`
* **Atributos:** `razon_social`, `rif`, `cedula` *(nullable)*

### 4. `relacion_laboral` (ED)
* **Nota de dominio:** Respalda la validación de vínculo laboral vigente en `RF-02` / `HU-03` al procesar planillas de cotización de trabajadores dependientes.
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_cuenta_empleador`, `fecha_ingreso`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_cuenta_empleador` → `cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `fecha_fin` *(nullable)*, `estado`

### 5. `beneficiario_previsional` (ED)
* **Nota de dominio:** Representa a los **derechohabientes** del afiliado descritos en el SRS/HU/CU.
* **Clave Primaria (PK):** `id_beneficiario`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `nombre`, `parentesco`, `fecha_nacimiento`, `sexo`, `discapacidad`

### 6. `planilla_cotizacion` (EF)
* **Clave Primaria (PK):** `id_planilla`
* **Claves Foráneas (FK):**
  * `id_cuenta_empleador` → `cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `periodo`, `fecha_entrega`, `monto_total`, `estado`

### 7. `detalle_planilla` (ED)
* **Clave Primaria (PK):** `id_detalles`
* **Claves Foráneas (FK):**
  * `id_planilla` → `planilla_cotizacion(id_planilla)`
  * `id_cuenta_afiliado` *(nullable)* → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `cedula`, `monto_bruto`, `estado`, `motivo_rechazo`

### 8. `registro_movimiento` (EF)
* **Clave Primaria (PK):** `id_movimiento`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `fecha`, `tipo`, `estado`

### 9. `aporte` (ED)
* **Nota de dominio:** `id_usuario` identifica al usuario operador/iniciador que registra el aporte; es `nullable` cuando el registro proviene de un proceso automático o conciliación batch.
* **Clave Primaria (PK):** `id_aporte`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
  * `id_usuario` *(nullable)* → `usuario(id_usuario)`
* **Atributos:** `tipo`, `fecha_recepcion`, `monto_bruto`, `monto_comision`, `monto_mora`, `monto_neto`

### 10. `traspaso_cuota` (ED)
* **Clave Primaria (PK):** `id_traspaso`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
  * `id_fondo_origen` → `fondo(id_fondo)`
  * `id_fondo_destino` → `fondo(id_fondo)`
* **Atributos:** `fecha_traspaso`, `cuotas_origen`, `cuotas_destino`, `estado`

### 11. `beneficio` (ED)
* **Clave Primaria (PK):** `id_beneficio`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimiento(id_movimiento)`
* **Atributos:** `fecha_entrega`, `tipo_beneficio`, `monto_neto`

### 12. `fondo` (EF)
* **Clave Primaria (PK):** `id_fondo`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `codigo`, `tipo_regimen`, `perfil_riesgo`

### 13. `cuenta_fondo` (ED / Tabla intermedia N:M)
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_fondo`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `cuenta_afiliado(id_cuenta_afiliado)`
  * `id_fondo` → `fondo(id_fondo)`
* **Atributos:** *Ninguno adicional*

### 14. `historial_cuota` (ED)
* **Clave Primaria (PK):** `id_historial_cuota`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondo(id_fondo)`
* **Atributos:** `fecha_cierre`, `valor_cuota`, `patrimonio_total`

### 15. `limite_normativo` (EF)
* **Clave Primaria (PK):** `id_limite`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondo(id_fondo)`
* **Atributos:** `tipo_limite`, `porcentaje_maximo`, `fecha_vigencia`

### 16. `registro_sistema` (EF)
* **Clave Primaria (PK):** `id_registro`
* **Claves Foráneas (FK):**
  * `id_usuario` *(nullable)* → `usuario(id_usuario)`
* **Atributos:** `tipo`, `hora`, `fecha`

---

## 2. Relaciones

| Entidad Origen | Cardinalidad | Entidad Destino | Rol / Nota |
| :--- | :---: | :--- | :--- |
| `usuario` | `1` — `0..1` | `cuenta_afiliado` | Un usuario puede tener una cuenta de afiliado |
| `usuario` | `1` — `0..1` | `cuenta_empleador` | Un usuario puede tener una cuenta de empleador |
| `usuario` | `1` — `0..N` | `aporte` | Usuario operador/iniciador del registro de aporte (FK opcional para procesos automáticos) |
| `usuario` | `1` — `0..N` | `registro_sistema` | Registro de auditoría/eventos (FK opcional) |
| `cuenta_afiliado` | `1` — `0..N` | `relacion_laboral` | Historial laboral del afiliado |
| `cuenta_empleador` | `1` — `0..N` | `relacion_laboral` | Historial laboral del empleador |
| `cuenta_empleador` | `1` — `N` | `planilla_cotizacion` | Planillas presentadas por el empleador |
| `planilla_cotizacion` | `1` — `N` | `detalle_planilla` | Líneas de detalle de la planilla |
| `cuenta_afiliado` | `0..1` — `0..N` | `detalle_planilla` | Afiliado asociado al detalle (FK opcional para rezagos o líneas no identificadas) |
| `cuenta_afiliado` | `1` — `0..N` | `beneficiario_previsional` | Derechohabientes (beneficiarios previsionales) registrados por el afiliado |
| `cuenta_afiliado` | `1` — `N` | `registro_movimiento` | Movimientos asociados a la cuenta |
| `registro_movimiento` | `1` — `1` | `aporte` | Especialización/detalle de movimiento de aporte |
| `registro_movimiento` | `1` — `1` | `traspaso_cuota` | Especialización/detalle de movimiento de traspaso |
| `registro_movimiento` | `1` — `1` | `beneficio` | Especialización/detalle de movimiento de beneficio |
| `cuenta_afiliado` | `1` — `N` | `cuenta_fondo` | Relación N:M con `fondo` |
| `fondo` | `1` — `N` | `cuenta_fondo` | Relación N:M con `cuenta_afiliado` |
| `fondo` | `1` — `N` | `historial_cuota` | Evolución histórica del valor cuota del fondo |
| `fondo` | `1` — `N` | `limite_normativo` | Límites regulatorios aplicables al fondo |
| `fondo` | `1` — `N` | `traspaso_cuota` | Rol: `fondo_origen` |
| `fondo` | `1` — `N` | `traspaso_cuota` | Rol: `fondo_destino` |