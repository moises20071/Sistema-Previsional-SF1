# Modelo Entidad-Relación (MER)

> **Leyenda:**  
> - **EF:** Entidad Fuerte  
> - **ED:** Entidad Débil  
> - **PK:** Clave Primaria (*Primary Key*)  
> - **FK:** Clave Foránea (*Foreign Key*)  

---

## 1. Entidades

### 1. `Usuario` (EF)
* **Clave Primaria (PK):** `id_usuario`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `nombre`, `apellido`, `correo`, `clave_hash`, `rol`

### 2. `Cuenta_afiliado` (EF)
* **Clave Primaria (PK):** `id_cuenta_afiliado`
* **Claves Foráneas (FK):**
  * `id_usuario` → `Usuario(id_usuario)`
* **Atributos:** `regimen`, `saldo_cuotas`, `saldo_monetario`, `cedula`, `fecha_nacimiento`, `sexo`

### 3. `Cuenta_empleador` (EF)
* **Clave Primaria (PK):** `id_cuenta_empleador`
* **Claves Foráneas (FK):**
  * `id_usuario` → `Usuario(id_usuario)`
* **Atributos:** `cedula`, `rif`

### 4. `relacion_laboral` (ED)
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_cuenta_empleador`, `fecha_ingreso`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `Cuenta_afiliado(id_cuenta_afiliado)`
  * `id_cuenta_empleador` → `Cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `fecha_fin`, `estado`

### 5. `beneficiario_previsional` (ED)
* **Clave Primaria (PK):** `id_beneficiario`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `Cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `nombre`, `parentesco`, `fecha_nacimiento`, `sexo`, `discapacidad`

### 6. `Planilla_cotizacion` (EF)
* **Clave Primaria (PK):** `id_planilla`
* **Claves Foráneas (FK):**
  * `id_cuenta_empleador` → `Cuenta_empleador(id_cuenta_empleador)`
* **Atributos:** `periodo`, `fecha_entrega`

### 7. `detalles_planilla` (ED)
* **Clave Primaria (PK):** `id_detalles`
* **Claves Foráneas (FK):**
  * `id_planilla` → `Planilla_cotizacion(id_planilla)`
  * `id_cuenta_afiliado` *(nullable)* → `Cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `cedula`, `monto_bruto`, `estado`, `motivo_rechazo`

### 8. `registro_movimientos` (EF)
* **Clave Primaria (PK):** `id_movimiento`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `Cuenta_afiliado(id_cuenta_afiliado)`
* **Atributos:** `fecha`, `tipo`, `estado`

### 9. `Aporte` (ED)
* **Clave Primaria (PK):** `id_aporte`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimientos(id_movimiento)`
  * `id_usuario` → `Usuario(id_usuario)`
* **Atributos:** `tipo`, `fecha_recepcion`, `monto_bruto`, `monto_comision`, `monto_mora`, `monto_neto`

### 10. `traspaso_cuotas` (ED)
* **Clave Primaria (PK):** `id_traspaso`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimientos(id_movimiento)`
  * `id_fondo_origen` → `fondos(id_fondo)`
  * `id_fondo_destino` → `fondos(id_fondo)`
* **Atributos:** `fecha_traspaso`, `cuotas_origen`, `cuotas_destino`, `estado`

### 11. `Beneficios` (ED)
* **Clave Primaria (PK):** `id_beneficio`
* **Claves Foráneas (FK):**
  * `id_movimiento` → `registro_movimientos(id_movimiento)`
* **Atributos:** `fecha_entrega`, `tipo_beneficio`, `monto_neto`

### 12. `fondos` (EF)
* **Clave Primaria (PK):** `id_fondo`
* **Claves Foráneas (FK):** *Ninguna*
* **Atributos:** `codigo`, `tipo_regimen`, `perfil_riesgo`

### 13. `Cuenta_fondos` (ED / Tabla intermedia N:M)
* **Clave Primaria Compuesta (PK):** `id_cuenta_afiliado`, `id_fondo`
* **Claves Foráneas (FK):**
  * `id_cuenta_afiliado` → `Cuenta_afiliado(id_cuenta_afiliado)`
  * `id_fondo` → `fondos(id_fondo)`
* **Atributos:** *Ninguno adicional*

### 14. `historial_cuotas` (ED)
* **Clave Primaria (PK):** `id_historial_cuota`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondos(id_fondo)`
* **Atributos:** `fecha_cierre`, `valor_cuota`, `patrimonio_total`

### 15. `limites_normativos` (EF)
* **Clave Primaria (PK):** `id_limite`
* **Claves Foráneas (FK):**
  * `id_fondo` → `fondos(id_fondo)`
* **Atributos:** `tipo_limite`, `porcentaje_maximo`, `fecha_vigencia`

### 16. `registro_sistema` (EF)
* **Clave Primaria (PK):** `id_registro`
* **Claves Foráneas (FK):**
  * `id_usuario` *(nullable)* → `Usuario(id_usuario)`
* **Atributos:** `tipo`, `hora`, `fecha`

---

## 2. Relaciones

| Entidad Origen | Cardinalidad | Entidad Destino | Rol / Nota |
| :--- | :---: | :--- | :--- |
| `Usuario` | `1` — `0..1` | `Cuenta_afiliado` | Un usuario puede tener una cuenta de afiliado |
| `Usuario` | `1` — `0..1` | `Cuenta_empleador` | Un usuario puede tener una cuenta de empleador |
| `Usuario` | `1` — `N` | `Aporte` | Usuario asociado al registro de aportes |
| `Usuario` | `1` — `0..N` | `registro_sistema` | Registro de auditoría/eventos (FK opcional) |
| `Cuenta_afiliado` | `1` — `0..N` | `relacion_laboral` | Historial laboral del afiliado |
| `Cuenta_empleador` | `1` — `0..N` | `relacion_laboral` | Historial laboral del empleador |
| `Cuenta_empleador` | `1` — `N` | `Planilla_cotizacion` | Planillas presentadas por el empleador |
| `Planilla_cotizacion` | `1` — `N` | `detalles_planilla` | Líneas de detalle de la planilla |
| `Cuenta_afiliado` | `1` — `N` | `detalles_planilla` | Afiliado asociado al detalle (FK opcional) |
| `Cuenta_afiliado` | `1` — `0..N` | `beneficiario_previsional` | Beneficiarios registrados por el afiliado |
| `Cuenta_afiliado` | `1` — `N` | `registro_movimientos` | Movimientos asociados a la cuenta |
| `registro_movimientos` | `1` — `1` | `Aporte` | Especialización/detalle de movimiento de aporte |
| `registro_movimientos` | `1` — `1` | `traspaso_cuotas` | Especialización/detalle de movimiento de traspaso |
| `registro_movimientos` | `1` — `1` | `Beneficios` | Especialización/detalle de movimiento de beneficio |
| `Cuenta_afiliado` | `1` — `N` | `Cuenta_fondos` | Relación N:M con `fondos` |
| `fondos` | `1` — `N` | `Cuenta_fondos` | Relación N:M con `Cuenta_afiliado` |
| `fondos` | `1` — `N` | `historial_cuotas` | Evolución histórica del valor cuota del fondo |
| `fondos` | `1` — `N` | `limites_normativos` | Límites regulatorios aplicables al fondo |
| `fondos` | `1` — `N` | `traspaso_cuotas` | Rol: `fondo_origen` |
| `fondos` | `1` — `N` | `traspaso_cuotas` | Rol: `fondo_destino` |