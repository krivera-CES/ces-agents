# ZIGGURAT — Penthouse Pricing (Allen Morris) · Análisis de Margen y Comisión
**Fuente única:** `Ziggurat.xlsx` recibido el 19 de agosto de 2026, posterior a la reunión y a la revisión de alcance.
**Modelo acompañante:** `Ziggurat_Modelo_Corregido_19Ago2026.xlsx`

> **Alcance.** Este documento se construye exclusivamente sobre el libro nuevo. Las sales orders anteriores (SO-00959 Opción 1 y Opción 2) quedan fuera y **no son referencia de precio ni de margen** para este paquete. Cualquier comparación contra ellas en versiones previas de este análisis queda anulada.

---

## 1. Titular

**Penthouse A está cotizado y es rentable: 39.87% de margen mezclado.**

| | Monto |
|---|---:|
| Venta (pre-impuesto) | $251,949.10 |
| Costo CES+ | $151,499.00 |
| **Utilidad bruta** | **$100,450.10** |
| Margen mezclado | **39.87%** |
| Impuesto 7% | $16,353.09 |
| **Valor de contrato** | **$268,302.19** |

Su lectura es correcta: hay espacio real para la comisión del desarrollador dentro de este precio. Con **10% de comisión el margen queda en 29.87%**, y se puede llegar hasta **19.87% de comisión** antes de caer por debajo de un piso del 20%.

Las dos cosas que hay que resolver antes de emitir: **PH-B y PH-C siguen al 0% de markup**, y **el libro subreporta nuestra propia utilidad en $39,848.65** por errores de fórmula.

---

## 2. Penthouse A — reconciliación por sección

| Sección | Venta (pre-imp.) | Costo | **Utilidad bruta** | Margen | Impuesto 7% | Contrato |
|---|---:|---:|---:|---:|---:|---:|
| Lighting & Automation | $67,349.30 | $40,410.00 | $26,939.30 | 40.00% | $4,131.11 | $71,480.41 |
| Audio + Media Room | $89,537.70 | $52,170.00 | $37,367.70 | 41.73% | $5,684.30 | $95,222.00 |
| Shades — Automation | $85,650.10 | $51,390.00 | $34,260.10 | 40.00% | $5,878.84 | $91,528.94 |
| Networking / CCTV / Access | $9,412.00 | $7,529.00 | $1,883.00 | 20.01% | $658.84 | $10,070.84 |
| **TOTAL PH-A** | **$251,949.10** | **$151,499.00** | **$100,450.10** | **39.87%** | **$16,353.09** | **$268,302.19** |

Audio cierra en 41.73% y no en 40% porque las diez líneas de bocinas Origin por zona llevan 50% (costo $350 → venta $700, exactamente 2×).

**Dónde está la utilidad:**

- **Audio es lo que más deja** — $37,367.70, el 37.2% de la utilidad de PH-A sobre el 34.4% del costo.
- **Shades es el segundo con $34,260.10** y contiene la línea individual más grande del libro: 12 Crestron Sheer a $2,800 de costo = $33,600, vendidas en $56,000.40.
- **Networking es el punto débil.** $9,412 de venta al 20% deja $1,883 — 3.7% de los ingresos, 1.9% de la utilidad. Y es la sección más verificable por el cliente (ver §5.1).

---

## 3. Cuatro defectos de fórmula en el libro

Son errores de fórmula, no criterios discutibles. Cada uno está trazado a una celda de la pestaña `Ziggurat PH - A`.

| # | Celda | Qué hace | Efecto |
|---|---|---|---:|
| 1 | `D111` | `=D110-(I107+D109)`. **`I107` está vacía** — debería ser `I106` ($7,529 de costo). Reporta **$9,412 de utilidad sobre $9,412 de venta**, aritméticamente imposible. Real: **$1,883.00**. | sobrestima $7,529.00 |
| 2 | `D64` | El "Total Quote" de Audio ya contiene el de Networking (`=H60+D63+D110`). **Sumar los cuatro totales impresos da $278,373.03. El contrato real es $268,302.19.** | sobrestima $10,070.84 |
| 3 | `I23` + `D28` | "COSTO CES+" suma el impuesto al costo (`=SUM(I3:I22)+D26`) y la fórmula de utilidad lo vuelve a restar (`=D27-(I23+D26)`). Lighting deja **$26,939.30**, no $22,808.19. | subestima $4,131.11 |
| 4 | `I84` + `D89` | Mismo doble descuento en Shades. Real: **$34,260.10**, no $28,381.26. | subestima $5,878.84 |
| 5 | fila 65 | **La sección de Audio no tiene fila de utilidad.** $37,367.70 no aparecen en ninguna parte del libro. | subestima $37,367.70 |

**Efecto neto: el libro muestra $60,601.45 de utilidad en PH-A. La real es $100,450.10 — estamos subreportando nuestro propio margen en $39,848.65.**

`‹RIESGO›` El defecto #2 es el peligroso. Si alguien lee los cuatro "Total Quote" y los suma, cotiza **$278,373.03** — $10,071 arriba del número que la hoja está construida para producir. Ese es un precio que nadie decidió.

---

## 4. Espacio para la comisión

Base = venta pre-impuesto. El 7% de sales tax es dinero del estado, no nuestro; pagar comisión sobre él es regalar dinero.

### Penthouse A solo (venta $251,949.10 · utilidad $100,450.10 · 39.87%)

| Comisión | Monto | Utilidad después | Margen resultante |
|---:|---:|---:|---:|
| 3% | $7,558.47 | $92,891.63 | 36.87% |
| 5% | $12,597.46 | $87,852.64 | 34.87% |
| 8% | $20,155.93 | $80,294.17 | 31.87% |
| **10%** | **$25,194.91** | **$75,255.19** | **29.87%** |
| 12.5% | $31,493.64 | $68,956.46 | 27.37% |
| 15% | $37,792.37 | $62,657.73 | 24.87% |
| 20% | $50,389.82 | $50,060.28 | 19.87% |

**Puntos de quiebre:**

| Para que el margen quede en | Comisión máxima |
|---|---:|
| 35% | 4.87% |
| 30% | 9.87% |
| 25% | 14.87% |
| 20% (piso sugerido) | 19.87% |
| Comisión que borra toda la utilidad | 39.87% |

**Cada punto de comisión cuesta $2,519.49.**

### Paquete completo de 3 penthouses (PH-B y PH-C al 40%)

Venta $621,174.09 · costo $373,034.00 · utilidad $248,140.09 · **39.95%**

| Comisión | Monto | Utilidad después | Margen |
|---:|---:|---:|---:|
| 5% | $31,058.70 | $217,081.39 | 34.95% |
| **10%** | **$62,117.41** | **$186,022.68** | **29.95%** |
| 15% | $93,176.11 | $154,963.98 | 24.95% |

Cada punto = **$6,211.74**. Si la comisión se escribe contra el contrato con impuesto en lugar de la venta pre-impuesto, un 10% cuesta **$3,979.55 adicionales** a cambio de nada.

`‹ACCIÓN›` Conseguir el porcentaje de comisión **y su base** por escrito antes de emitir este precio.

---

## 5. PH-B y PH-C — el punto abierto más grande

Ambas hojas ya traen alcance completo (Lighting + Audio + Shades), lo cual cierra el hueco de audio que existía antes. Pero **las dos siguen al 0% de markup.**

| | Costo | Venta al 40% | Utilidad creada | Contrato (con imp.) |
|---|---:|---:|---:|---:|
| PH-B — Lighting | $30,435.00 | $50,725.00 | $20,290.00 | $53,692.42 |
| PH-B — Audio | $28,505.00 | $47,508.33 | $19,003.33 | $50,390.58 |
| PH-B — Shades | $25,145.00 | $41,908.33 | $16,763.33 | $44,748.58 |
| **PH-B total** | **$84,085.00** | **$140,141.66** | **$56,056.66** | **$148,831.58** |
| PH-C — Lighting | $36,890.00 | $61,483.33 | $24,593.33 | $65,203.83 |
| PH-C — Audio + Media Room | $51,170.00 | $85,283.33 | $34,113.33 | $90,669.83 |
| PH-C — Shades | $49,390.00 | $82,316.67 | $32,926.67 | $87,962.17 |
| **PH-C total** | **$137,450.00** | **$229,083.33** | **$91,633.33** | **$243,835.83** |
| | | | **$147,690.00** | |

`‹ACCIÓN — PRIORIDAD MÁXIMA›` **Hay $221,535.00 de costo en el libro con cero margen, equivalentes a $147,690.00 de utilidad al 40%.** Confirmar antes de mandar nada: ¿PH-B y PH-C son armados internos de costo, o alguno ya se le mostró a Allen Morris como precio? Si alguno ya salió, estamos vendiendo esas unidades a costo.

### Paquete completo si las tres se cotizan consistentemente

| | Venta (pre-imp.) | Costo | Utilidad | Margen | Impuesto | **Contrato** |
|---|---:|---:|---:|---:|---:|---:|
| PH-A | $251,949.10 | $151,499.00 | $100,450.10 | 39.87% | $16,353.09 | $268,302.19 |
| PH-B | $140,141.66 | $84,085.00 | $56,056.66 | 40.00% | $8,689.92 | $148,831.58 |
| PH-C | $229,083.33 | $137,450.00 | $91,633.33 | 40.00% | $14,752.50 | $243,835.83 |
| **Total** | **$621,174.09** | **$373,034.00** | **$248,140.09** | **39.95%** | **$39,795.51** | **$660,969.60** |

---

## 6. Riesgos de costo a cerrar antes de emitir

### 6.1 La base de costo de Ubiquiti puede estar subestimada `‹RIESGO›`

Los $4,154 de equipo Ubiquiti en PH-A están costeados **exactamente al precio público de la tienda de Ubiquiti** — UDM-Pro-Max $599, USW-Pro-Max-48-PoE $1,299. Hoy la tienda de EE.UU. agrega un **recargo del 7.85%** encima: $599 → $646 y $1,299 → $1,401.

Dos consecuencias:

1. Si compramos al precio con recargo, el costo está subestimado en **~$326**, y el margen realizado de la sección Networking baja de 20% a aproximadamente **13.7%**.
2. **El cliente puede verificar cada línea de Ubiquiti en treinta segundos.** Son los únicos artículos del paquete con precio público. Crestron, Origin Acoustics y las persianas son precio de dealer sin MSRP publicado — los márgenes de 40% y 50% ahí son invisibles. Ubiquiti al 20% es la única sección totalmente transparente.

`‹ACCIÓN›` Confirmar con compras el costo real puesto en bodega. Si carga el recargo, o se reprecia esa sección o se acepta el 13.7%.

### 6.2 Permits se cobra dos veces por unidad `‹REVISAR›`

Permits aparece **tanto en Lighting como en Audio** de cada penthouse, y en ninguna sección de Shades:

| | Lighting | Audio | Shades | Total |
|---|---:|---:|---:|---:|
| PH-A | $4,000 | $4,000 | $0 | $8,000 |
| PH-B | $4,000 | $3,000 | $0 | $7,000 |
| PH-C | $4,000 | $4,000 | $0 | $8,000 |
| | | | | **$23,000** |

Si el permiso es por unidad y no por disciplina, hay aproximadamente **$11,000 de costo duplicado** — que al 40% son $18,333 de venta.

### 6.3 Mismo producto, tres costos distintos `‹REVISAR›`

"Crestron Shades — Sheer" está costeada a **$2,800 (PH-A), $2,200 (PH-B), $2,400 (PH-C)**. Probablemente sea diferencia de tamaño, pero es la línea de costo más grande del paquete ($116,590 entre las tres unidades) y no está documentada.

Mismo problema en números de parte: **CAEN-7X2 está a $600 en PH-A y a $500 en PH-C.** Un mismo part number no puede tener dos costos.

### 6.4 La hoja no es apta para cliente `‹RIESGO›`

La pestaña PH-A lleva columnas de Unit Cost, Total Cost, Total Profit y Total Margin, más celdas anotadas **"PROPOSAL AHT"** — nuestra comparación con el competidor. Si esa pestaña llega a Allen Morris, entregamos toda nuestra estructura de margen y nuestra lectura de la oferta rival.

Además: el encabezado sigue diciendo **"Mark Up"** cuando la fórmula es `=costo/(1−F)`, que es **margen**. El 40% de esa columna es un markup de 66.7% sobre costo; el 50% es un markup de 100%. Cambiar el nombre antes de que lo lea un tercero.

Cosmético pero visible: `PH-A!K81:K82`, `PH-B!K72:K73`, `PH-C!K77:K78` muestran errores de división entre cero donde Permits y Shop Drawings tienen cantidad 0.

---

## 7. Lista de acciones

| # | Acción | Responsable | Valor en juego | Cuándo |
|---|---|---|---:|---|
| 1 | Confirmar que PH-B / PH-C **no** se emitieron a costo | KR | **$147,690** | Inmediato |
| 2 | Corregir `PH-A!D111` (`I107` → `I106`) y separar Networking de `D64` | Estimación | $10,071 de error de precio | Antes de emitir |
| 3 | Conseguir el % de comisión **y su base** por escrito | KR | $2,519/pt (PH-A) · $6,212/pt (paquete) | Antes de emitir |
| 4 | Quitar columnas de costo/utilidad/margen y notas "PROPOSAL AHT" de la versión cliente | Estimación | Confidencialidad del margen | Antes de emitir |
| 5 | Confirmar costo real Ubiquiti vs. el recargo de 7.85% | Compras | $326 + 6.3 pts de margen en esa sección | Esta semana |
| 6 | Resolver el doble cobro de permits | Estimación | ~$11,000 de costo | Esta semana |
| 7 | Documentar los tres costos de persiana; unificar el costo de CAEN-7X2 | Estimación | $116,590 de costo sin verificar | Esta semana |
| 8 | Corregir las fórmulas de utilidad con doble descuento de impuesto | Estimación | Exactitud del reporte | Esta semana |
| 9 | Renombrar "Mark Up" → "Margen %" en todas las hojas | Estimación | Prevención de errores | Esta semana |

---

## 8. Puntos abiertos

- **La propuesta AHT** está referenciada dentro de la hoja PH-A pero no está en el proyecto. Con ella puedo normalizar la comparación alcance por alcance.
- **Ingresos recurrentes = $0** en todo el modelo. Tres penthouses en Crestron con 28–30 keypads cada uno son una anualidad de contrato de servicio que no estamos cotizando.
- **Margen de Networking al 20% vs. 40% del resto.** Si se sube Networking al 40%, PH-A gana $2,824 adicionales de utilidad. Decidir si el 20% es estrategia o inercia.
