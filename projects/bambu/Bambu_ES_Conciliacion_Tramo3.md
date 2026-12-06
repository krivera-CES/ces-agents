# BAMBÚ EL SALVADOR — Conciliación del Tramo 3
*CES Plus, Inc. · revisión al 31-jul-2026*

> **Estado al 31-jul-2026.** Unilumin y KALA MARKETING quedaron pagados al 100%. No hay saldo con ningún vendor. La única relación abierta es CES Plus ↔ Javier (cobros).
>
> **Decisión del 31-jul-2026 (KR).** CES Plus alinea su aplicación interna del Tramo 1 a la del cliente. Contrato, cobrado y Tramo 3 global no cambian. RET-00229 pasa a 105,828.80 y RET-00230 pasa a 65,412.70. El detalle está en `claude/Bambu_ES_Discrepancia_Tramo3_Cliente.md`.
>
> El tracker `Bambu Team Project.xlsx` **dejó de ser fuente de verdad** para la aplicación por Sales Order. Tiene AB29 guardada como texto, Y21 hardcodeada y Hoja1 con el pago #693 contra SO-00617. Zoho Books es la fuente.

## Estado objetivo por Sales Order

### SO-00659 · BAMBU LOURDES, S.A. de C.V. · Bambú City Center · 193,609.00

| Tramo | Monto | Documento | Estado |
|---|---:|---|---|
| Tramo 1 | 89,474.50 | retainer de 89,474.50 | Cobrado |
| Tramo 2 | 38,721.80 | NPE 19,044.82 + cobrado 19,676.98 | Cobrado |
| Tramo 3 | **65,412.70** | RET-00230 (editar desde 26,959.20) | No exigible. Sin instalación ni Acta |

### SO-00660 · BAMBU ZONA ROSA, S.A. de C.V. · Opico, Santa Ana, Zacatecoluca · 292,196.00

| Tramo | Monto | Documento | Estado |
|---|---:|---|---|
| Tramo 1 | 127,928.00 | retainer de 127,928.00 | Cobrado |
| Tramo 2 | 58,439.20 | NPE 31,729.36 + cobrado 26,709.84 | Cobrado |
| Tramo 3 | **105,828.80** | RET-00229 (editar desde 144,282.30) | Exigible. Tres pantallas instaladas |

```
SO-00659:  89,474.50 + 38,721.80 +  65,412.70 = 193,609.00 ✔
SO-00660: 127,928.00 + 58,439.20 + 105,828.80 = 292,196.00 ✔
Tramo 3 global: 65,412.70 + 105,828.80 = 171,241.50 ✔
```

## Margen

| Concepto | Monto | % |
|---|---:|---:|
| Contrato total | 485,805.00 | 100.00% |
| (−) NPE liquidado por el cliente | −50,774.18 | 10.45% |
| Ingreso neto CES Plus | 435,030.82 | 89.55% |
| (−) UNILUMIN PO-00756 (pagado 100%) | −175,690.20 | 36.16% |
| (−) KALA MARKETING (pagado 100%) | −136,589.76 | 28.12% |
| **Margen con costos ya registrados** | **122,750.86** | **25.27%** |

**Faltan por registrar:** flete marítimo, agente aduanal, montaje, viáticos, cámaras Verkada e internet. El 25.27% va a bajar cuando entren.

## Caja al 31-jul-2026 (todos los vendors liquidados)

| Concepto | Monto |
|---|---:|
| Cobrado al cliente | 263,789.32 |
| (−) UNILUMIN, PO-00756 completo | −175,690.20 |
| (−) KALA MARKETING, completo | −136,589.76 |
| **Posición de caja del proyecto** | **−48,490.64** |

CES Plus lleva **48,490.64 puestos de su propio bolsillo** en este proyecto. Los vendors están pagados por adelantado respecto de lo cobrado.

```
Cobrando RET-00229 (105,828.80):              +57,338.16
Cobrando además RET-00230 (65,412.70):       +122,750.86  = margen contable
```

El cobro de RET-00229 es lo que devuelve el proyecto a positivo. Los 65,412.70 de City Center quedan diferidos hasta el Acta de Recepción de ese sitio, sin fecha.

## Errores a corregir en el tracker

1. **Tramo 1 mal aplicado.** SO-00660 pasa a 127,928.00 y SO-00659 a 89,474.50.
2. **AB29 guardada como texto** (`'$89,474.50'`). Rompe `AB27` y `AD27`. Reescribir como número.
3. **Y21 hardcodeada en 214,402.50** contra 217,402.50 reales (X21 = X29+X30). Cambiar por `=X21`.
4. **Hoja1: el pago #693 de 89,474.50 figura contra SO-00617.** Reasignar a la Sales Order que corresponda.
5. **K30** trae un monto (68,605.00) donde va el número de factura de KALA.
6. **Descripción de SO-00660 incorrecta.** Dice "Zacatecoluca, Lourdes, Opico". Las locaciones son **Opico, Santa Ana y Zacatecoluca**. Ese "Lourdes" mal puesto se confundió con la razón social BAMBU LOURDES y originó toda la discrepancia. Corregir en Zoho.
7. **Anticipo Unilumin 54,515.50 = 31.03%** del PO-00756 contra el 30% contractual (52,707.06). Diferencia de 1,808.44. Cerrar contra la factura final, ahora que el PO está liquidado.

## Pendiente: asignación del NPE

| Fuente | SO-00659 | SO-00660 | Total cobrado |
|---|---:|---:|---:|
| Tracker (Y12 / Y16) | NPE 19,044.82 → 19,676.98 | NPE 31,729.36 → 26,709.84 | 46,386.82 |
| Nota de chat | NPE 31,729.36 → 6,992.44 | NPE 19,044.82 → 39,394.38 | 46,386.82 |

Diferencia por sociedad: 12,684.54. El total cobrado es idéntico, así que no afecta el Tramo 3. Pedir a Javier su desglose para alinear también el Tramo 2.

## Antes de enviar RET-00229

1. Confirmar que RET-00229 y RET-00230 estén en **Draft**. Si están en Sent o Approved, va nota de crédito, no edición.
2. Confirmar la razón social impresa en RET-00133 (89,474.50 → BAMBU LOURDES) y RET-00134 (127,928.00 → BAMBU ZONA ROSA). Si alguna está cruzada, se reemite: son contribuyentes separados y no se resuelve reaplicando.
3. Corregir el typo de RET-00229: la descripción dice "SO-006660".
4. Agregar fecha de vencimiento, instrucciones bancarias, línea de impuestos y nota de retención. Hoy no trae ninguna.
5. Adjuntar el Acta de Recepción firmada de Opico, Santa Ana y Zacatecoluca. Las tres.
6. Los retainers son anticipos. El cierre exige factura final por Sales Order aplicando todos los retainers.
7. Compliance de folios al 36% (4 de 11). Faltan 7 documentos.

*Fuentes: RET-00133, RET-00134, RET-00229, RET-00230 (Zoho Books); cuadro del cliente vía WhatsApp, 31-jul-2026; confirmación verbal de liquidación de Unilumin y KALA, 31-jul-2026.*
