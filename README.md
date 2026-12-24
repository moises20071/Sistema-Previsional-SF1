# Sistema-Previsional-SF1

Sistema previsional y financiero para la gestión integral de aportes, fondos de pensiones y cálculo de prestaciones bajo dos regímenes mutuamente excluyentes por cuenta de afiliado:

- **CCI (Régimen de Capitalización Individual):** Cuentas individuales invertidas en hasta cinco multifondos de distinto perfil de riesgo, con valorización diaria sincronizada al cierre de NYSE (precisión de 6 decimales) y traspasos liquidados al 4.º día hábil bursátil.
- **CPP (Régimen de Caja de Previsión Profesional):** Operado mediante un fondo único colectivo, con acceso a prestaciones exclusivas como subsidios por maternidad, incapacidad temporal y préstamos.

El diseño cubre cuatro subsistemas principales: recaudación mensual y acreditación en cuotas (incluyendo mora, rezagos y comisiones), valorización diaria y límites normativos, expedientes de beneficios y derechohabientes, y un motor actuarial basado en tablas biométricas oficiales para proyecciones (Retiro Programado vs. Renta Vitalicia) y liquidaciones mensuales.

## Documentación de diseño

- [Contexto y alcance del proyecto](docs/contexto_y_alcance_del_proyecto.md)
- [SRS, Historias de Usuario y Casos de Uso](docs/srs_hu_y_cu.md)
  - [Diagrama de Casos de Uso — Módulo 1](docs/assets/diagrama_cu_modulo_1.png)
  - [Diagrama de Casos de Uso — Módulo 2](docs/assets/diagrama_cu_modulo_2.png)
  - [Diagrama de Casos de Uso — Módulo 3](docs/assets/diagrama_cu_modulo_3.png)
  - [Diagrama de Casos de Uso — Módulo 4](docs/assets/diagrama_cu_modulo_4.png)
- [Modelo Entidad-Relación (MER)](docs/modelo_entidad_relaci_n_mer.md)
- [Documento de Arquitectura de Software (SAD)](docs/SAD.md)
