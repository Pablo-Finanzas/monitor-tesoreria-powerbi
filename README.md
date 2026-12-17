# Monitor Financiero de Tesorería, Riesgo Cambiario (NIF B-15) y Covenants

Proyecto de Business Intelligence financiero desarrollado en **Power BI** para el monitoreo ejecutivo de una empresa importadora (2022–2026), integrando cuentas por pagar en dólares, deuda bancaria a tasa variable y eficiencia de caja con series históricas oficiales del **Sistema de Información Económica (SIE) de Banxico** (TC FIX, TIIE 28D, TIIE Fondeo y CETES 28D).

> **Nota metodológica:** Caso práctico de portafolio con datasets financieros simulados cruzados contra indicadores macroeconómicos reales de Banxico al 15 de diciembre de 2026.

---

## Objetivo de negocio

Responder tres preguntas críticas para Dirección Financiera y Tesorería:
1. **Desempeño y liquidez:** ¿Por qué se deterioró el EBITDA frente a presupuesto y cuánto dinero pierde la empresa por mantener efectivo ocioso al 0%?
2. **Exposición cambiaria (NIF B-15):** ¿Cuál es el impacto realizado y no realizado por fluctuación cambiaria en cuentas por pagar en USD y en qué proveedores se concentra el riesgo?
3. **Resiliencia ante choques (Stress Testing):** ¿Qué combinación de alza en el dólar, tasas de interés o caída operativa provoca el incumplimiento del *covenant* bancario de cobertura de intereses (`2.50x`)?

---

## Vistas del tablero

### 1. Resumen Ejecutivo (`01 | Resumen Ejecutivo`)
Monitoreo de EBITDA Real vs. Presupuesto, evolución de la deuda bancaria frente a la razón de cobertura de intereses (`Covenant 2.50x`) y costo de oportunidad del efectivo ocioso frente a CETES 28D.

![Resumen Ejecutivo](imagenes/01_resumen_ejecutivo.png)

### 2. Riesgo Cambiario y Valuación NIF B-15 (`02 | Riesgo Cambiario`)
Cruce mensual entre el tipo de cambio FIX y la fluctuación cambiaria realizada, exposición abierta en USD por proveedor y criticidad, y tabla de auditoría contable por proveedor y país.

![Riesgo Cambiario](imagenes/02_riesgo_cambiario.png)

### 3. Simulador de Estrés What-If (`03 | Simulador de Estrés`)
Panel interactivo con tres palancas de choque (Tipo de Cambio MXN/USD, Tasa Banxico en puntos base y Variación Operativa de EBITDA) con semáforo automático de cumplimiento contractual y sensibilidad mensual.

![Simulador de Estrés](imagenes/03_simulador_estres.png)

---

## Principales hallazgos del análisis (2022–2026)

* **Paradoja de tesorería:** Entre 2022 y 2026 se acumuló una desviación de **-$45.8M MXN** en EBITDA frente a presupuesto (`$223.0M` real vs. `$268.7M` presupuestado). En paralelo, la deuda bancaria creció hasta **$97.6M MXN** al cierre de 2026 mientras la empresa mantenía **$17.2M MXN** de efectivo ocioso en cheques al 0%, acumulando **$6.35M MXN** en costo de oportunidad frente a CETES 28D.
* **Concentración de riesgo cambiario:** Sobre **$30.81M USD** de compras históricas, permanecen abiertos **$1.02M USD** al corte (`-$425K MXN` de pérdida cambiaria no realizada al FIX de `$19.8737`). Aproximadamente el **40%** de esta exposición abierta (`$406K USD`) se concentra en un solo proveedor crítico (*Apex Hydraulic Systems LLC*).
* **Vulnerabilidad al tipo de cambio vs. tasas:** Aunque en el escenario base de 2026 la cobertura cumple (`3.40x`), bajo un escenario de estrés moderado (**+$1.50 MXN** en dólar y **+100 pb** en tasa Banxico), el EBITDA cae de `$33.6M` a **`$24.0M MXN`** y los intereses suben de `$9.9M` a **`$10.8M MXN`**, llevando la cobertura a **`2.21x`** (*incumplimiento de covenant en 10 de 12 meses*). El impacto cambiario (`-$9.6M MXN`) golpea casi **10 veces más fuerte** que el choque de tasas (`+$0.96M MXN`).

### Recomendaciones de Tesorería
1. **Cobertura cambiaria prioritaria:** Contratar *forwards* de tipo de cambio sobre las importaciones de proveedores críticos para proteger el margen EBITDA.
2. **Optimización de caja y deuda:** Destinar parte del efectivo ocioso (`$17.2M MXN` sobre el mínimo operativo de `$6.0M`) al prepago de deuda a tasa variable o a inversión en instrumentos referenciados a CETES.

---

## Arquitectura del modelo y lógica DAX

### Modelo en esquema de estrella
* **Tablas de hechos:** `Fact_CxP_USD`, `Fact_Deuda`, `Fact_Caja_y_EBITDA`, `Fact_Indicadores_Macro` (Banxico SIE).
* **Dimensiones:** `Dim_Calendario` (con relación activa por fecha de emisión/cierre y relación inactiva hacia fecha de pago), `Dim_Proveedores`.
* **Parámetros What-If:** `p_Choque_TC`, `p_Choque_Tasa_pb`, `p_Choque_EBITDA`.

![Modelo Estrella](imagenes/04_modelo_estrella.png)

### Medidas DAX destacadas (organizadas en `_Medidas`)
* **Valuación NIF B-15 (`01_Cambiario`):** Uso de `USERELATIONSHIP` para separar compras (fecha de emisión) de pagos efectivos (fecha de pago), calculando fluctuación cambiaria realizada y no realizada al cierre.
* **Saldos semiaditivos y convención bancaria (`02_Deuda`):** Uso de `MAX(Fecha_Cierre)` para reportar saldos insolutos al último corte sin duplicar meses, y cálculo de intereses con `SUMX` en base `días reales / 360` diferenciando `TIIE 28D` y `TIIE Fondeo`.
* **Eficiencia de caja (`03_Tesoreria`):** Cálculo iterativo del costo de oportunidad sobre excedentes en cheques y brecha de rendimiento frente a `CETES 28D`.
* **Simulación y formato condicional dinámico (`04_Simulador`):** Evaluación de escenarios con `SWITCH(TRUE(), ...)` y medida hexadecimal para semáforo automático de cumplimiento del covenant (`2.50x`).

---

## Exploración y revisión técnica

* **Versión ejecutiva en PDF:** Puedes consultar o descargar el informe completo de 3 páginas directamente en [`Monitor_Tesoreria_Banxico.pdf`](Monitor_Tesoreria_Banxico.pdf).
* **Archivo fuente (`.pbix`):** Disponible bajo solicitud para revisiones técnicas del modelo estrella, transformaciones en Power Query y lógica DAX.

---

## Herramientas utilizadas
`Power BI Desktop` · `Power Query (M)` · `DAX` · `Modelado Dimensional (Esquema de Estrella)` · `SIE Banxico`
