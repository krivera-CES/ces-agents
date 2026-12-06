# ZIGGURAT — Modelo comercial consolidado
**Fecha:** 21 de agosto de 2026 · **Fuente de costo:** `Ziggurat.xlsx` recibido 19-Ago-2026 (posterior a la reunión y a la revisión de alcance)
**Fuente de conteo y áreas:** set eléctrico R24, E-701 — *"TOTAL NO. OF UNITS 18"*, 39,686 sf
**Modelo en Excel:** `Ziggurat_Modelo_Corregido_19Ago2026.xlsx` (no se puede alojar aquí; vive en la carpeta de trabajo del proyecto)

> Las sales orders anteriores (SO-00959 Opción 1 y Opción 2) quedan fuera de este modelo. No son referencia de precio ni de margen.

---

## 1. Parámetros acordados

| Parámetro | Valor |
|---|---|
| Margen objetivo | **40%** en todas las unidades y en el bloque D |
| Comisión del desarrollador | **20%** |
| Base de la comisión | **Venta pre-impuesto** — decidido y cerrado |
| Impuesto sobre ventas | 7%, excluyendo Permits y Shipping de la base gravable |

---

## 2. Los tres penthouses con costo real

| Unidad | Costo CES+ | Venta al 40% | Utilidad bruta | Comisión 20% | Utilidad neta |
|---|---:|---:|---:|---:|---:|
| Penthouse A | $151,499.00 | $252,498.33 | $100,999.33 | $50,499.67 | $50,499.66 |
| Penthouse B | $84,085.00 | $140,141.67 | $56,056.67 | $28,028.33 | $28,028.34 |
| Penthouse C | $137,450.00 | $229,083.33 | $91,633.33 | $45,816.67 | $45,816.66 |
| **Total** | **$373,034.00** | **$621,723.33** | **$248,689.33** | **$124,344.67** | **$124,344.66** |

Al 40% de margen, una comisión del 20% se lleva exactamente la mitad de la utilidad y nos deja 20% neto sobre la venta.

---

## 3. Modelo de costo para las 15 unidades sin armado

Ajustado sobre las tres unidades con costo real, alcance core (lighting + audio + shades):

**Costo = $53,218.57 fijo por unidad + $20.49 por pie cuadrado**

Back-check: PH-A +2.33% · PH-B +1.18% · PH-C −3.16%.

### Residencial completo — 18 unidades, 39,686 sf

| | Monto |
|---|---:|
| Costo CES+ | $1,771,132.77 |
| Venta al 40% | $2,951,887.98 |
| Utilidad bruta | $1,180,755.21 |
| Comisión 20% | $590,377.56 |
| **Utilidad neta** | **$590,377.65** |
| Impuesto 7% | $188,767.58 |
| **Valor de contrato** | **$3,140,655.56** |

`‹LÍMITE›` Solo 3 de 18 unidades tienen armado de costo real. Es dimensionamiento de pipeline, no cotización. El modelo se ajustó sobre penthouses y probablemente sobrestima las unidades chicas: el fijo de cabecera pesa demasiado en un apartamento de 1,288 sf.

`‹OPORTUNIDAD›` Cinco de las quince unidades sin cotizar repiten un layout del Nivel 2 — **301=201, 305=205, 306=206, 307=207, 308=208**. Diseño ya hecho, costo de ingeniería cero incremental.

---

## 4. Bloque D — Amenidades y áreas comunes

### D1 — Alcance ya tarifado
**$220,928** de costo. CCTV, control de acceso, Wi-Fi, audio ambiental, control de iluminación y cortinas en garaje, nivel 1, mezanine, oficinas, amenidades y fachada. Cada tarifa es precio real de compra CES.

### D2 — Allowance por las once líneas sin tarifar

| Concepto | Cant. | Costo unit. | Total | Origen |
|---|---:|---:|---:|---|
| Interfaz de liberación de piso por ascensor | 10 | $2,000 | $20,000 | PLANO — ELEV. 01 a 10 |
| Call box Butterfly en entradas residenciales | 6 | $2,800 | $16,800 | **ASUNCIÓN — conteo pendiente Rev 6** |
| Cámaras 360° | 24 | $500 | $12,000 | REUNIÓN |
| Brazos vehiculares | 5 | $3,500 | $17,500 | REUNIÓN |
| Cortina enrollable muelle de carga | 1 | $6,000 | $6,000 | REUNIÓN |
| Allowances abiertas | — | — | $20,000 | 4 sin definir |
| **Equipo** | | | **$92,300** | |
| Labor y material @ 75.8% | | | $69,963 | ratio del histórico CES |
| **COSTO D2** | | | **$162,263** | |

**Costo D total = $383,191.40**

`‹ACCIÓN›` Las tarifas unitarias de D2 son estimadas internamente. Reemplazar con cotización de vendor antes de que el número salga a cliente — especialmente los call boxes, donde no existe el conteo de entradas.

### Rango del bloque D

| Escenario | Costo | Venta al 40% | Utilidad |
|---|---:|---:|---:|
| Bajo — solo lo tarifado | $220,928 | $368,213 | $147,285 |
| **Medio — allowance calculado** | **$383,191** | **$638,652** | **$255,461** |
| Alto — allowance +50% | $464,323 | $773,872 | $309,549 |

Honorario de diseño e ingeniería sobre D (10%): **$63,865** — se emite firme, aparte del valor de construcción.

---

## 5. Consolidado del proyecto

| Bloque | Costo | Venta 40% | Utilidad | Impuesto | Contrato | Comisión 20% | Utilidad neta |
|---|---:|---:|---:|---:|---:|---:|---:|
| A · B · C — 3 Penthouses | $373,034 | $621,723 | $248,689 | $39,758 | $661,481 | $124,345 | $124,345 |
| Resto residencial — 15 unidades | $1,398,099 | $2,330,165 | $932,066 | $149,010 | $2,479,174 | $466,033 | $466,033 |
| D — Amenidades y áreas comunes | $383,191 | $638,652 | $255,461 | $40,841 | $679,493 | $127,730 | $127,730 |
| **TOTAL** | **$2,154,324** | **$3,590,540** | **$1,436,216** | **$229,608** | **$3,820,148** | **$718,108** | **$718,108** |

---

## 6. Las tres palancas de negociación, en orden de valor

1. **Sacar el bloque D de la base de comisión.** El desarrollador es el comprador de D; no tiene lógica que cobre comisión sobre lo que él mismo compra. Vale **$127,730** y la utilidad neta total sube a **$845,838**.
2. **Base pre-impuesto, ya cerrada.** Contra base con impuesto, ahorra **$37,753** sobre el edificio completo.
3. **Excluir permits y freight de la base de comisión.** Son pass-through, no venta con margen. Sobre las 18 unidades baja la base ~$153,000 y ahorra unos **$30,600** más.

Si la comisión se mantiene en 20% sobre precio fijo, el margen neto queda en 20%. Un gross-up parcial de **+9.09% de precio deja 25% neto**, que es donde debe ponerse el piso.

---

## 7. Errores corregidos del libro recibido

El libro `Ziggurat.xlsx` subreporta la utilidad de PH-A en **$39,848.65** por cuatro defectos de fórmula ya comunicados a Estimación:

| Celda | Defecto | Efecto |
|---|---|---:|
| `PH-A!D111` | `I107` vacía; debe ser `I106` | sobrestima $7,529.00 |
| `PH-A!D64` | El total de Audio ya contiene el de Networking | sobrestima $10,070.84 |
| `PH-A!I23` + `D28` | Impuesto restado dos veces (Lighting) | subestima $4,131.11 |
| `PH-A!I84` + `D89` | Impuesto restado dos veces (Shades) | subestima $5,878.84 |
| fila 65 | Audio sin fila de utilidad | subestima $37,367.70 |

---

## 8. Riesgos abiertos

- **Costo Ubiquiti.** Los $4,154 de PH-A están al precio público de store.ui.com. La tienda US agrega hoy 7.85% de recargo. Si compramos con recargo, el margen de Networking baja de 20% a ~13.7%. Es además la única sección que el cliente puede verificar en línea.
- **Permits duplicados.** Aparece en Lighting y en Audio de cada unidad, no en Shades. ~$11,000 de costo posiblemente duplicado.
- **Persianas con tres costos.** "Crestron Shades — Sheer" a $2,800 (PH-A), $2,200 (PH-B), $2,400 (PH-C). Es la línea más grande del paquete: $116,590.
- **CAEN-7X2** costeado a $600 en PH-A y $500 en PH-C.
- **La pestaña PH-A no es apta para cliente** — lleva columnas de costo, utilidad y margen, más anotaciones "PROPOSAL AHT".
- **Ingresos recurrentes = $0.** Monitoreo y contrato de servicio sobre 10 ascensores, cámaras en todos los niveles y control de acceso building-wide no está en ningún número.

---

## 9. Cómo se presenta al cliente

Un solo documento, **dos secciones comerciales separadas**. El cliente pidió verlo todo junto y se puede; lo que no se puede es fundir los dos números.

Los bloques residenciales los paga el **comprador de cada unidad** con dinero de la venta. El bloque D lo paga el **desarrollador** con presupuesto de construcción. Presentados sumados, el desarrollador netea uno contra el otro y pide descuento en D usando un volumen residencial que ni siquiera es dinero suyo.
