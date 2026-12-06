# BAMBÚ EL SALVADOR — Discrepancia del Tramo 3 planteada por el cliente
*CES Plus, Inc. · 31-jul-2026 · complemento de `claude/Bambu_ES_Conciliacion_Tramo3.md`*

> **DECISIÓN (31-jul-2026, KR).** CES Plus alinea su aplicación interna de pagos a la del cliente. Los valores del contrato, lo cobrado y el Tramo 3 global no cambian. Lo que cambia es a qué Sales Order quedó aplicado cada retainer de Tramo 1. Se ajustan RET-00229 y RET-00230 en borrador. Ver "Estado objetivo" al final.

## La tabla que envió el cliente

| Sales Order | Sociedad | Referencia | Pago Parcial (44.8%) | Pago 20% | Restante (35.2%) | Monto Total |
|---|---|---|---:|---:|---:|---:|
| SO-00659 | BAMBU LOURDES, S.A. de C.V. | Bambú City Center | 89,474.50 | 38,721.80 | 65,412.70 | 193,609.00 |
| SO-00660 | BAMBU ZONA ROSA, S.A. de C.V. | Resto Locaciones (Opico, Santa Ana, Zacatecoluca) | 127,928.00 | 58,439.20 | 105,828.80 | 292,196.00 |
| **Total** | | | **217,402.50** | **97,161.00** | **171,241.50** | **485,805.00** |

La tabla cierra sola. Cada fila suma su Monto Total y los globales son correctos.

## Lo que nunca estuvo en disputa

| Concepto | Cliente | CES Plus | Estado |
|---|---:|---:|---|
| Contrato total | 485,805.00 | 485,805.00 | Igual |
| Cobrado a la fecha | 263,789.32 | 263,789.32 | Igual |
| Tramo 1 global | 217,402.50 | 217,402.50 | Igual |
| Tramo 2 SO-00659 | 38,721.80 | 38,721.80 | Igual |
| Tramo 2 SO-00660 | 58,439.20 | 58,439.20 | Igual |
| Tramo 3 global | 171,241.50 | 171,241.50 | Igual |
| Mapeo sociedad ↔ Sales Order | SO-00659 = Lourdes / SO-00660 = Zona Rosa | Idéntico | Igual |

**No hay diferencia de monto ni de titularidad.** La única diferencia fue a qué Sales Order se aplicó cada retainer de Tramo 1.

## La diferencia: aplicación del Tramo 1

| Sales Order | T1 según cliente | T1 según tracker CES | Delta |
|---|---:|---:|---:|
| SO-00659 (City Center) | 89,474.50 | 127,928.00 | 38,453.50 |
| SO-00660 (Resto Locaciones) | 127,928.00 | 89,474.50 | 38,453.50 |

127,928.00 − 89,474.50 = **38,453.50**. Ese monto explica el 100% del descuadre del Tramo 3, en direcciones opuestas, y por eso el total global no se mueve.

## Por qué se adopta la versión del cliente

El tracker `Bambu Team Project.xlsx` tiene errores documentados que afectan justo esta zona:

1. **AB29 guardada como texto** (`'$89,474.50'`), lo que rompe `AB27` y `AD27`.
2. **Hoja1 registra el pago de 89,474.50 contra SO-00617**, no contra SO-00660. Es el pago exacto en disputa.
3. **Y21 hardcodeada** en 214,402.50 contra 217,402.50 reales.

El tracker no es fuente confiable para la aplicación por Sales Order. Zoho Books sí. La versión del cliente es consistente con el mapeo sociedad ↔ Sales Order que ambas partes comparten.

## Estado objetivo (a reflejar en Zoho y en el tracker)

### SO-00659 · BAMBU LOURDES, S.A. de C.V. · Bambú City Center · 193,609.00

| Tramo | Monto | Documento | Estado |
|---|---:|---|---|
| Tramo 1 | 89,474.50 | retainer de 89,474.50 | Cobrado |
| Tramo 2 | 38,721.80 | NPE 19,044.82 + cobrado 19,676.98 | Cobrado |
| Tramo 3 | **65,412.70** | RET-00230 (editar desde 26,959.20) | **No exigible.** Sin instalación ni Acta |

### SO-00660 · BAMBU ZONA ROSA, S.A. de C.V. · Opico, Santa Ana, Zacatecoluca · 292,196.00

| Tramo | Monto | Documento | Estado |
|---|---:|---|---|
| Tramo 1 | 127,928.00 | retainer de 127,928.00 | Cobrado |
| Tramo 2 | 58,439.20 | NPE 31,729.36 + cobrado 26,709.84 | Cobrado |
| Tramo 3 | **105,828.80** | RET-00229 (editar desde 144,282.30) | **Exigible.** Tres pantallas instaladas |

Comprobación:
```
SO-00659:  89,474.50 + 38,721.80 + 65,412.70 = 193,609.00 ✔
SO-00660: 127,928.00 + 58,439.20 + 105,828.80 = 292,196.00 ✔
Tramo 3:   65,412.70 + 105,828.80 = 171,241.50 ✔
```

## Único punto que puede forzar reemisión en lugar de edición

Si el PDF de RET-00133 (89,474.50) o RET-00134 (127,928.00) trae impresa una razón social distinta a la que le corresponde bajo esta asignación, ese documento se reemite. Reasignar entre SO dentro del mismo contribuyente es una aplicación contable. Cruzar entre BAMBU LOURDES y BAMBU ZONA ROSA no lo es: son contribuyentes separados en El Salvador, cada uno con su declaración y sus retenciones.

Verificación mínima: abrir los dos PDF y leer el encabezado.

## Pendiente relacionado: asignación del NPE

| Fuente | SO-00659 | SO-00660 | Total cobrado |
|---|---:|---:|---:|
| Tracker (Y12 / Y16) | NPE 19,044.82 → 19,676.98 | NPE 31,729.36 → 26,709.84 | 46,386.82 |
| Nota de chat | NPE 31,729.36 → 6,992.44 | NPE 19,044.82 → 39,394.38 | 46,386.82 |

Diferencia por sociedad: 12,684.54. El total cobrado es el mismo. Confirmar contra los comprobantes de NPE y contra el registro de Javier, para que el Tramo 2 también quede alineado entre ambas partes.

## Impacto en caja y en exposición

| Concepto | Monto |
|---|---:|
| Caja disponible hoy (Unilumin liquidado) | 6,145.26 |
| (+) Cobro de RET-00229 ajustada | 105,828.80 |
| (−) Saldo KALA MARKETING | −54,635.90 |
| **Disponible tras cerrar KALA** | **57,338.16** |

Con el ajuste, 65,412.70 quedan diferidos hasta el Acta de Recepción de Bambú City Center, contra 26,959.20 bajo la asignación anterior. Son 38,453.50 adicionales sujetos a una instalación sin fecha. No es pérdida, es diferimiento. La caja cubre a KALA en los dos escenarios.

## Nota de nomenclatura (causa raíz del enredo)

Las tres locaciones instaladas son **Opico, Santa Ana y Zacatecoluca**. El tracker y los cuadros las describen como "Zacatecoluca, Lourdes, Opico". Ese "Lourdes" es una locación mal nombrada que se confundió con la razón social BAMBU LOURDES, S.A. de C.V. (que corresponde a Bambú City Center). Corregir la descripción de SO-00660 en Zoho, o el error se repite en cada cuadro que alguien arme.

*Fuentes: `Bambu Team Project.xlsx` (tracker, con errores documentados); RET-00133, RET-00134, RET-00229, RET-00230 (Zoho Books); cuadro del cliente vía WhatsApp, 31-jul-2026; decisión de KR, 31-jul-2026.*
