# BUONOCORE — BASE DE DISEÑO AV
### Para el equipo de diseño de CES Plus · R1 · 28 ago 2026

**Proyecto:** Residencia Buonocore · 10952 Monte Rosa Dr, Palm Beach Gardens FL 33412 · Panther National, Lote 37
**Fase:** DISEÑO. **CES Plus hace el diseño AV.** El precio viene después de la aprobación del cliente.
**Alcance:** una casa (2 niveles + casa de piscina). El cliente propuso dos; solo tenemos planos de esta. Cuando lleguen los de la segunda, **se diseña de cero — no se copia.**

> **CAMBIO EN R1 — el cliente pidió expresamente VERKADA.** Verkada reemplaza toda la mitad de seguridad del stack: **cámaras, control de acceso, intercom de entrada y alarma.** La red (gateway, switches, APs) **se queda en Ubiquiti** — Verkada no hace WiFi ni ruteo. Ver §6, que es nueva y cambia varias cosas de fondo.

**Marcas:** ✅ está en un plano (dato duro) · 🟡 propuesta mía, mejórenla · 🔴 no dibujen todavía

---

## 1. Nuestro encargo

**No existe diseño AV ni de bajo voltaje en las 149 hojas.** Ni parlantes, ni access points, ni cámaras, ni puntos de datos independientes, ni ubicaciones de cortinas, ni layout de rack. Verificado hoja por hoja y por extracción de texto: los símbolos `SP` existen en las leyendas de A2.3, E3.0 e ID-1E, pero **ninguno está usado en planta.**

Sí existen y son dato duro: **77 canales de control de iluminación (E4.0), 17 keypads (ID-1E/2E) y 10 salidas de TV (E2.0/E2.1).** Sobre eso construimos.

**Cabecera fijada por los planos: cuarto 103 "A/V".** La nombran el arquitecto, el ingeniero (unifilar E1.0) y el interiorista. Contiene LCA/LCB/LCC. No se mueve sin coordinación.

### Hojas a tener abiertas

| Hoja | Para qué |
|---|---|
| **E4.0** | Cuadros LCA/LCB/LCC — el conteo real de canales |
| **E1.0** | Unifilar: LCA/LCB/LCC en cuarto 103. Circuitos de cortinas y seguridad |
| **E2.0 / E2.1** | Las 10 salidas de TV con circuito y altura |
| **ID-1E / ID-2E** | Los 17 keypads. Y la leyenda de Control 4 |
| **ID-1R / ID-2R** | Acabados de cielo — dónde sí y dónde no van parlantes empotrados |
| **ID-5 / ID-13** | Nicho de 5″ para TV de 85″. Altura de cielo del principal |
| **A2.1B** | **Cuadro de puertas y ventanas** — base para cortinas *y* para contactos de alarma |

---

## 2. ✅ Canales de control de iluminación (E4.0)

Transcribí los tres cuadros línea por línea. **La aritmética verifica: mi transcripción suma exactamente el total impreso en cada cuadro.**

| Tipo | LCA | LCB | LCC | **Total** | Módulo que corresponde |
|---|---:|---:|---:|---:|---|
| LED DIM | 19 | 22 | 17 | **58** | CLX-2DIMU8 |
| STRIP LIGHT | 4 | 4 | 0 | **8** | CLX-2DIMU8 **o** FLV8 — depende del driver |
| MAG XFORMER DIM (paisaje) | 0 | 0 | 3 | **3** | CLX-2DIMU8 |
| 🔴 **MOTOR SPEED** (ventiladores) | 0 | 6 | 2 | **8** | 🔴 **NO es dimmer** |
| **ACTIVOS** | **23** | **32** | **22** | **77** | |
| Reservadas / en blanco | 27 | 24 | 13 | **64** | |
| **POSICIONES DIBUJADAS** | | | | **141** | |

Carga conectada: 5,829 W en tres gabinetes.

### 🔴 Tres trampas aquí

**a) Los 8 canales `MOTOR SPEED` no son dimmeo.** Un CLX-2DIMU8 sobre un motor de ventilador es problema de garantía y de ruido. Necesitan **3 módulos de velocidad (4 canales c/u)**.
> ⚠️ **Si alguien dimensiona esto dividiendo 77 entre 8, los ventiladores quedan mal en silencio y se descubre en puesta en marcha.**

**b) 77 activos vs 141 dibujadas.** Diseñar a los activos = **9 × CLX-2DIMU8**. Diseñar a la capacidad dibujada = **18**. Es la variable más grande del proyecto y es **decisión del cliente**, no supuesto nuestro.

**c) El tipo de driver no está dicho en ningún lado.** Si los coves y las cintas son **0-10V**, van en CLX-2DIMFLV8 y **el electricista necesita jalar un conductor de control que nadie le ha pedido.** Base de arranque: 9 × DIMU8, hasta 5 marcados como convertibles.

🟠 **Además:** LCC 319–326 son 8 filas `LED DIM` sin watts ni descripción. Y el cuadro de transformadores X20/X21/X22 está **en blanco en todas sus columnas** — el diseño de iluminación de paisaje no existe, pero ya está cableado a nuestro tablero. **Excluirlo por escrito y ofrecerlo aparte.**

---

## 3. ✅ Lo demás que ya está trazado

**17 keypads** — 14 en ID-1E, 3 en ID-2E. Extraídos por texto y verificados: ninguno cae en la leyenda. Confirmados a la vista: Vestíbulo 100, Baño principal 105 (2), Medio baño 108, muro Sala/Comedor (grupo de 5 gangs), Terraza 110, Cabaña 117.
🟠 **Tarea (~1 h):** asignar los 11 restantes a su número de cuarto sobre ID-1E/ID-2E, antes de dibujar el plano de control.

**10 salidas de TV**, todas a +72″ AFF salvo la del principal:

| TV | Cuarto | Circuito | Nota |
|---|---|---|---|
| 1 | Dormitorio principal 107 | A-29 | con datos |
| 2 | **Terraza cubierta 110** | B-28 | **EXTERIOR** |
| 3 | **Sala 121** | B-12 | ✅ **85″ en nicho de 5″** |
| 4 | **Keeping Room 123** | B-25 | ✅ **85″ en nicho de 5″**, cara opuesta del mismo muro |
| 5 | Suite Jr 133 | B-27 | |
| 6 | **Terraza 115 (casa piscina)** | D-15 | **EXTERIOR** |
| 7 | Dormitorio 204 | C-15/17 | |
| 8 | Lounge 201 | C-6 | |
| 9 | Dormitorio 212 | C-4 | |
| 10 | Dormitorio 216 | C-3 | |

🟡 **Sin TV en los planos y vale la pena proponerlos ahora, en diseño, cuando no cuesta nada:** Oficina 207 y Terraza cubierta 206.

**Circuitos que el ingeniero ya reservó para cosas que nosotros diseñamos:**

| Tablero B | Descripción | Qué nos dice |
|---|---|---|
| circ. 3 | **"2ND FL MOT. SHADES"** 20/1 | Alguien ya asumió cortinas en nivel 2 |
| lado der. | **"1ST FL. M. SHADES"** 15/1 | Y en nivel 1 |
| circ. 28 | **"OUTDOOR SCREEN"** + 2 salidas en Terraza 110 | Pantallas Fenetex (A2.1B) |
| circ. 31 | **"SECURITY SYSTEM"** 20/1, 1 kVA | ✅ **Es la alimentación del panel de alarma Verkada.** Ya está prevista |

**Mecánico:** 7 sistemas (HP-1…7 / AHU-1…7) + MAU con BACnet + deshumidificador DH-1 con humidistato. M1.0 pide termostato programable de 7 días a 48″ AFF en todos. → **7 termostatos + humidistato + gateway a integrar.**

---

## 4. ⚠️ Restricciones de diseño

### 4.1 Cielos de madera machimbrada — la más importante

**Sala 121, Keeping Room 123, Comedor 122, Dormitorio principal 107, terrazas 110 y 115** llevan **machimbrado de madera teñida** (ID-1R; Palm City Millwork 1×6 pino grado D, grado de tinte).

🔴 **Son los cinco mejores cuartos de audio de la casa.** Empotrar parlantes implica cortar madera teñida terminada: el ebanista y el interiorista se van a oponer, y **el corte no se parcha.**

**Dibujen las tres alternativas como opciones, no como plan B:**
1. Corte con anillo de acabado suministrado por el ebanista para que empate
2. In-wall en el perímetro — no toca el cielo, cambia la imagen sonora
3. **Drivers lineales ocultos en los coves LED de 4″ mínimo que ID-1R ya especifica** — la más elegante; cambia la ruta de cableado

🔴 **Se decide antes de que suba el cielo. Después, el cable ya está en el lugar equivocado.**

> ⚠️ **Nota nueva con Verkada:** esta restricción **también aplica a las cámaras de plafón interiores y a los APs.** Cualquier equipo empotrado en los cielos de machimbrado entra en la misma conversación con el ebanista. Resuélvanla una sola vez, para parlantes, cámaras y APs juntos.

### 4.2 El nicho de 5″ para las dos pantallas de 85″

ID-5 acota **5″ de profundidad para TV de 85″ en ambas caras del muro de chimenea**, con una chimenea de vapor Bio Flame de 98″ en medio.

- **Soporte inclinable o articulado NO cabe.** Es soporte plano de bajo perfil, y **se selecciona antes de que el ebanista construya el nicho.**
- **Ninguna fuente cabe detrás.** Todo va al rack del 103 por HDBaseT/AVoIP — eso define el conteo de receptores.
- Dos paneles de 85″ espalda con espalda + vapor de agua = calor, humedad y refuerzo compartido.

🔴 **Una reunión de coordinación con contratista, ebanista, proveedor de chimenea y estructural, antes de enmarcar el muro. Por correo no se resuelve.**

### 4.3 Alturas y muros

Los RCP **no traen cotas de altura.** Las derivé de la sección A4.0 y de ID-13:
**Nivel 1: 11′-0″ a 12′-0″** · garaje 9′-0″ · **nivel 2: ~9′-6″** · escalera ~25′-6″ · principal +11′-2″/+11′-6″ ✅

💡 A esas alturas **todo parlante, cámara, AP y cortina necesita andamio o elevador.** Cambia la secuencia y hay que pedir las ventanas de trabajo con eso en mente.

**Muros: CMU al exterior, tabla-roca sobre perfil metálico al interior** (A2.1B). Son las dos peores condiciones para 5/6 GHz — **el conteo de APs va generoso**, y toda penetración en CMU necesita camisa prevista, no barreno posterior.

**Ambiente costero con lago y piscina inmediata:** todo equipo exterior con clasificación de intemperie y corrosión. 🔴 **El keypad de la Terraza 110 debe ser versión intemperie — el HZ2-KPCN es pieza de interior.**

**Casa de piscina separada:** corridas enterradas en tubería, coordinadas con civil y hardscape. 🔴 **Si vacían la terraza antes de que entre nuestra tubería, se acabó.**

---

## 5. 🟡 Propuesta inicial — punto de partida, no instrucción

**Audio — 20 zonas.** Interiores (Origin): Sala, Keeping, Comedor, Cocina, Keeping Kitchen, Vestíbulo+Escalera, Principal, Baño principal, Suite Jr, Mud+Lavandería, Lounge, Oficina, Dorms 204/212/216. Exteriores (Coastal Source): Terraza 110, terraza de piscina + fogata (con sub enterrado), Terraza 115/cabaña, cocina de verano, Terraza 206.
Opcionales: entrada, cava, garajes, sauna.

> 💡 **Con 2 × DM-NAX-8ZSA + 1 × 4ZSA quedan 20 zonas compradas y 20 en uso: cero reserva.** Cualquier agregado futuro pide amplificador nuevo, retrabajo de rack y segunda visita de programación.
> **Proponer 3 × 8ZSA = 24 zonas, 4 de reserva.** Cuesta un delta de 4 zonas hoy y le compra al cliente cava, ambos garajes y entrada como mejora prepagada — después solo parlante y cable. **Es el argumento más limpio del proyecto.**

**Red — Ubiquiti (no cambia con Verkada).** ~62 puntos, 7 APs. Topología en 3 puntos: núcleo en **103** · satélite en **209** (acorta cada corrida de nivel 2 ~60 pies) · satélite en **P-STO 118** (evita 10 corridas de 200 pies a la cabaña).
🔴 Ninguno de los dos satélites está dibujado. **Si no nos los dan, +~2,400 pies de Cat6.** Pedirlos en la primera reunión.

**Cable estimado:** ~8,600 pies de Cat6 · ~3,500 de cable de parlante · ~2,750 de Cresnet. Basado en corridas promedio de 82′ (nivel 1 poniente), 122′ (nivel 1 oriente), 101′ (nivel 2 vía satélite), 198′ (casa de piscina), +10% de ineficiencia de ruteo. **El 103 está en el cuadrante noroeste, no al centro** — eso encarece el cableado y así está calculado.
🟠 Coastal Source usa cable enterrado propietario con conectores — no es la misma compra ni la misma mano de obra.

**Surround: no hay cuarto de cine.** Candidatos reales: Sala 121, Keeping 123, Lounge 201. Se proponen como opcional con un Anthem MRX.

---

## 6. 🆕 VERKADA — plataforma de seguridad completa

**Decisión del cliente: cámaras + control de acceso + intercom + alarma en Verkada.** La red se queda en Ubiquiti.
**Vía de compra: distribuidor / socio autorizado** — Verkada es venta exclusiva por canal y **no publica precios de lista.** 🔴 Confirmar margen y, sobre todo, **quién queda como titular de la organización de Command** (ver 6.4).

### 6.1 Lo que cambia respecto a un CCTV convencional

| Tema | Implicación de diseño |
|---|---|
| **No hay NVR** | La cámara **es** el grabador (almacenamiento a bordo, 30 a 365 días según modelo). **Libera espacio de rack en el 103** — bueno, porque ahí ya viven LCA/LCB/LCC. Pero: **si una cámara falla o la roban, se pierde su grabación.** Para las cámaras críticas (entrada, motor court) evaluar respaldo en nube extendido |
| **Presupuesto PoE sube** | Todo es PoE y algunos modelos piden 802.3at/bt. **Recalcular el presupuesto de watts de los switches, no solo el conteo de puertos.** Es el error clásico al cambiar a Verkada |
| **Dependiente de la nube** | Command es la única interfaz de administración. Sin internet, las cámaras siguen grabando localmente pero **el cliente pierde vista remota y administración.** 🔴 **Falla de WAN redundante (segundo ISP o LTE en el gateway) deja de ser lujo y pasa a ser requisito de diseño** |
| **Licencia obligatoria por dispositivo** | Ver 6.4. **No es opcional y no es única** |
| **Integración con Crestron** | 🔴 Ver 6.5. **Es el punto que más puede molestar al cliente si no se habla ahora** |

### 6.2 Cámaras — 11 🟡

Mismas ubicaciones y razonamiento de línea de vista que la revisión anterior; cambia la familia de producto. **Modelo exacto lo confirma el rep de Verkada** — aquí van familias, no números de parte cerrados.

| # | Ubicación | Familia sugerida | Razón |
|---:|---|---|---|
| 1 | Entrada principal / Vestíbulo 100 | Domo exterior (CD) | Cubre las puertas de entrada. **Puede quedar cubierta por el intercom** — ver 6.3 |
| 2–3 | Motor court norte y sur | 💡 **Un multisensor (CH/CY) en lugar de dos domos** | Un solo dispositivo, **una sola licencia, un solo punto de datos**, cubriendo las dos ramas del acceso. Es la optimización más clara del set |
| 4 | Patio lateral norte | Bala (CB) | Colindancia de 175′ — corredor ciego, tiro largo |
| 5 | Patio lateral sur | Bala (CB) | Patio de equipos de piscina + generador + condensadoras (blanco de robo) |
| 6–7 | Terraza 110, extremos norte y sur | Domo exterior (CD) | Terraza, jacuzzi 111, fogata 112, sun shelf 114, cocina de verano |
| 8 | Plafón casa piscina 115 | Domo exterior (CD) | **Mira de vuelta al poniente — cubre la línea de vista de riesgo de ahogamiento que la casa NO ve.** Es la cámara que no se debe recortar |
| 9 | Fachada posterior / lago | Bala (CB) | Colindancia oriente, 130.8′ al lago — el acceso sin barda |
| 10 | Puerta lateral Mud Room 129 | Domo (CD/CM) | Entrada secundaria, la que de verdad se usa |
| 11 | Acceso cabaña / sauna | Domo (CM) | Accesos 116/117/119 y ducha exterior |

💡 **Si el cliente quiere reducir:** el multisensor del motor court ya baja el conteo de 12 a 11. Las siguientes en salir serían la 4 y la 11. **La 8 (casa de piscina) no se toca** — es la única que ve la alberca desde afuera.
🟡 **Opcional a proponer:** lectura de placas en el motor court. Panther National es comunidad cerrada, así que probablemente no haga falta — pero es barato preguntarlo ahora.

### 6.3 Control de acceso, intercom y alarma 🟡

**Puertas controladas — 3 propuestas.** El cuadro de puertas ✅ **A2.1B** es la base: tiene 13 tipos exteriores con material y marco, que es justo lo que necesita el proveedor de herrajes.

| Puerta | Cuarto | Nota |
|---|---|---|
| Entrada principal | Vestíbulo 100 | Puertas tipo 1, (2) 3′-0″×9′-0″, aluminio/vidrio |
| Puerta lateral | Mud Room 129 | La de uso diario |
| Cabaña | 117 | Acceso al área de alberca |

🔴 **Coordinación nueva que antes no existía:** el control de acceso necesita **cerradura eléctrica o electroimán, botón de salida (REX) y contacto de posición de puerta** en cada hoja. Eso **no es alcance nuestro** — es del proveedor de herrajes y del contratista. **Hay que emitirles una hoja de requisitos por puerta, con el tipo de puerta de A2.1B, antes de que se compren los herrajes.** Si los herrajes llegan sin preparación eléctrica, no hay control de acceso.

**Intercom en la entrada.** 🟠 La leyenda de E2.0 trae **timbre convencional y chime** — el arquitecto asumió timbre de botón. El intercom Verkada (familia TD) lo reemplaza: es PoE, necesita **caja de respaldo específica** en el Vestíbulo 100 y **el circuito del chime probablemente se abandona.** Avisarle al eléctrico ahora, no en obra.

**Alarma.** Panel (familia BP/BE) + teclado (BK) + sensores de puerta/ventana y movimiento.
✅ **La alimentación ya existe: tablero B circuito 31, "SECURITY SYSTEM", 20/1, 1 kVA.** No hay que pedirla.

> 💡 **Sinergia que vale oro para la planeación:** los contactos de alarma se cuentan sobre **los mismos vanos** que las cortinas. **Un solo ejercicio de conteo sobre A2.0/A2.0A/A2.0B/A2.1A/A2.1B alimenta dos entregables.** Háganlo una vez, bien, y sirve para los dos. Ver §7.

### 6.4 🔴 Licencias — hay que hablarlo con el cliente EN DISEÑO

Datos verificados con la documentación de Verkada:

- **La licencia es obligatoria por dispositivo:** una licencia de cámara por cámara, una licencia de puerta por puerta controlada.
- **Plazos: 1, 5 o 10 años.** Decisión tomada: **presentamos 5 y 10 lado a lado, con su costo por año**, para que el cliente elija con el número a la vista.
- **Las licencias se sincronizan a una sola fecha de vencimiento por organización de Command** (promedio ponderado). No vencen por separado.
- **Al vencer: 30 días de gracia, y después se pierde el acceso a Command.** Los equipos **siguen grabando** si están en red, y la grabación se recupera al restablecer la licencia (mientras siga dentro del periodo de retención) — **pero el cliente no puede ver ni administrar nada.**

🔴 **Las dos preguntas que hay que cerrar antes de comisionar:**

1. **¿Quién es el titular de la organización de Command?** Los equipos se dan de alta en una organización durante la instalación — así que esto se decide **antes**, no después. Si queda a nombre de CES Plus, cargamos con la obligación y la responsabilidad de la renovación de por vida. Si queda a nombre del cliente, necesitamos su organización creada desde el día uno.
2. **¿Quién administra la renovación?** En una casa no hay departamento de TI que vigile un aviso de vencimiento. **Un correo perdido a los 5 años deja al cliente sin acceso a su sistema de seguridad.** Como compramos vía distribuidor, hay que dejar por escrito quién avisa y quién factura.

### 6.5 🔴 Verkada NO aparece integrado con Crestron

Revisé la lista pública de socios de integración de Verkada: **no aparecen Crestron, Control4, Savant ni Lutron.** Las categorías son control de acceso y credenciales, cerraduras, VMS, prevención de pérdidas, gestión de incidentes, operaciones de seguridad, identidad, notificaciones y red.

**Qué significa para el diseño:** la seguridad vive en **su propia app (Verkada Command)**, separada de la interfaz de control AV. **El cliente va a esperar ver las cámaras en la pantalla táctil Crestron de la sala.** Con esta combinación, por defecto, no las va a ver.

**Tres caminos, y hay que ponerlos sobre la mesa ahora:**

1. **Aceptar dos apps** — Crestron para casa, Command para seguridad. Es lo normal en instalaciones Verkada y es gratis. Solo hay que decírselo al cliente **antes**, no en la entrega.
2. **Integración por API** — Verkada tiene API. Es **desarrollo a la medida, no un driver de catálogo**: se cotiza como ingeniería, se mantiene, y se puede romper con una actualización de plataforma.
3. **Verificar con el rep si existe driver de terceros.** 🟠 Que Crestron no esté en la lista de socios **no prueba** que no exista un driver de un tercero. **Confirmarlo con Verkada antes de prometerle nada al cliente.**

> ⚠️ **Recordatorio:** los planos todavía dicen **Control 4** para iluminación (§7, decisión 1). Si esa decisión termina en Control 4 en vez de Crestron, **esta misma pregunta de integración hay que volver a hacerla** para esa plataforma.

---

## 7. 🔴 Cortinas y contactos de alarma — bloqueado por el mismo conteo

Hay dos circuitos dedicados de cortinas en el tablero B, así que alguien ya las asumió. Pero **no hay ninguna cortina dibujada, ni cuadro de tratamientos, ni cantidades** — A2.1B lista 26 tipos de ventana con medidas pero sin conteo, y los tags en planta son gráficos vectorizados que no se pueden contar automáticamente.

Lo que sí se sabe del carácter del alcance:

| Vano | Medida | Dónde |
|---|---|---|
| Puerta 6 | **20′-0″ × 11′-0″**, 4 rieles con bolsillo | Sala 121 |
| Puerta 5 | **18′-8″ × 11′-0″**, 4 rieles con bolsillo | Sala / Keeping |
| Puerta 11 | 16′-10″ × 9′-6″ | Principal 107 |
| Ventanas J y W | **11′-0″ de alto** | Escalera |

🔴 **Dos cortinas de 11 pies de alto por 18 y 20 de ancho no son producto de catálogo** — son ensambles de motor acoplado.

➡️ **TAREA #1 DE ESTA FASE: contar los vanos con tag en A2.0/A2.0A/A2.0B/A2.1A/A2.1B, cuarto por cuarto.**
**Ese mismo conteo alimenta el cuadro de cortinas Y el conteo de contactos de alarma Verkada.** Sin él no hay ninguno de los dos, y **las cortinas tienen el tiempo de entrega más largo del proyecto** — un "sí" tardío detiene la entrega de la casa.

---

## 8. 🔴 Decisiones que bloquean el diseño

| # | Decisión | Quién responde | Qué desbloquea |
|---:|---|---|---|
| 1 | **¿Crestron o Control 4?** A2.3, ID-1E e ID-2E dicen *"wall switch on Control 4 lighting system"* y el símbolo está usado en planta | Cliente + interiorista | **Todo el paquete de iluminación y keypads.** Es lo primero |
| 2 | **¿Tableros a 141 posiciones o a los 77 circuitos activos?** | Cliente | Duplica o mantiene el hardware de dimmeo |
| 3 | **Alcance de cortinas + quién cuenta los vanos** | Contratista + cliente | Cortinas **y** contactos de alarma. El de mayor tiempo de entrega |
| 4 | **Machimbrado: ¿se corta, o vamos a in-wall / cove?** | Cliente + interiorista + ebanista | Los 5 mejores cuartos de audio — **y las cámaras y APs de plafón** |
| 5 | 🆕 **¿Quién es titular de la organización de Verkada Command, y quién administra la renovación?** | **Cliente + CES Plus** | **Se decide antes de dar de alta el primer equipo.** No se puede dejar para la entrega |
| 6 | 🆕 **¿Aceptamos dos apps (Crestron + Command), o se cotiza integración por API?** | Cliente | La expectativa de ver cámaras en la pantalla táctil. **Hablarlo antes, no en la entrega** |
| 7 | 🆕 **Herrajes de las 3 puertas controladas** — cerradura eléctrica, REX y contacto de posición | Contratista + proveedor de herrajes | **Antes de que se compren los herrajes.** Si llegan sin preparación, no hay control de acceso |
| 8 | **¿Quién suministra los 10 televisores?** Nadie está asignado | Contratista | Selección de soporte (el nicho de 5″ lo hace específico al panel) |
| 9 | **¿Nos dan clóset en el 209 y en P-STO 118?** | Contratista | Topología de red |
| 10 | **Tipo de driver LED** (fase / ELV / 0-10V) | Ingeniero + proveedor de luminarias | Reparto DIMU8 vs FLV8 + el conductor de control |
| 11 | **¿Quién suministra termostatos, humidistato y BACnet?** | Contratista | Alcance de integración + 7 puntos |
| 12 | **¿Surround dónde? ¿Cuántas cámaras? ¿Hasta dónde la música en el jardín?** | Cliente | Alcance de las tres opcionales |

---

## 9. Entregables y secuencia

| # | Entregable |
|---:|---|
| 1–3 | **Plantas AV/BV** nivel 1, nivel 2, casa de piscina + exteriores |
| 4 | **RCP AV** (parlantes, APs, cámaras de plafón) — debe resolver el machimbrado |
| 5 | **Elevación de rack, cuarto 103** — 🔴 verificar dimensiones en obra primero. **Sin NVR, pero con más presupuesto PoE** |
| 6 | **Unifilar del sistema** |
| 7 | **Mapa de canales de control**, canal por canal contra LCA/LCB/LCC — *nuestro entregable más fuerte* |
| 8 | **Cuadro de grabado de keypads (17)** |
| 9 | **Cuadro de zonas de audio** |
| 10 | **Cuadro de cortinas + contactos de alarma** — 🔴 bloqueado hasta el conteo de vanos |
| 11 | **Solicitud de tubería y cajas** al ingeniero y al contratista |
| 12 | **Carta de carga térmica del cuarto 103** al ingeniero mecánico |
| 13 | 🆕 **Cuadro de dispositivos Verkada con su licencia** — cámaras, puertas, intercom, alarma, a 5 y 10 años |
| 14 | 🆕 **Hoja de requisitos de herrajes por puerta** al contratista y al proveedor |
| 15 | 🆕 **Diagrama de red con VLAN de seguridad y presupuesto PoE en watts**, no solo puertos |

```
SEM 1  Resolver decisiones 1, 3, 5 y 7 · verificar cuarto 103 en obra
       Conteo de vanos (tarea #1) · asignar cuarto a los 11 keypads
       Confirmar con el rep de Verkada: modelos, PoE por modelo, driver Crestron
SEM 2  Entregables 1–3 · Entregable 7 (no depende de nada, arranca ya)
       Entregables 12 y 14 — EMITIR ESTA SEMANA
SEM 3  Entregable 4 tras resolver el machimbrado · Entregables 5, 6 y 15
       Entregable 11 — ANTES del rough-in eléctrico
SEM 4  Entregables 8, 9, 10, 13 · paquete a revisión del cliente
```

---

## 10. Las cuatro cosas urgentes de esta semana

**1. Solicitud escrita de tubería y cajas de bajo voltaje**, al ingeniero y a Jason, **antes del rough-in del electricista.** Ningún plano asigna la tubería, camisas y cajas a nadie: son ~120 ubicaciones de dispositivo, 17 cajas de keypad, 3 gabinetes y corridas enterradas a la casa de piscina, con muros de CMU. **Si se descubre tarde es barrenar mampostería terminada, y como es el primer trabajo con este contratista no hay precedente de quién lo absorbe.** Va con una matriz de demarcación de una página —*CES suministra / contratista suministra / contratista instala*— cubriendo tubería, camisas, cajas, refuerzos, barrenado, resane, andamio y elevador, y daño al equipo antes de la entrega. **Es el riesgo más barato de cerrar y el más caro de dejar abierto.**

**2. Carta de carga térmica del cuarto 103** al ingeniero mecánico. La nota clave 7 de **M2.0** dice textualmente que *"la capacidad de AHU-4 deberá verificarse una vez que se seleccione el equipo de bajo voltaje / AV / control de iluminación en el cuarto."* **Es una obligación con fecha, ya sellada en un plano firmado.** Se emite aunque el rack sea preliminar. 💡 Con Verkada la carga baja un poco — no hay NVR — pero **la carta se emite igual.**

**3. Hoja de requisitos de herrajes** para las 3 puertas controladas, al contratista y al proveedor de herrajes. **Antes de que se compren las puertas.** Es una hoja y evita que el control de acceso quede muerto.

**4. Conteo de vanos con tag.** Bloquea cortinas **y** contactos de alarma. Un solo ejercicio, dos entregables.

---

## 11. 🟠 Contradicciones en el juego que afectan nuestro diseño

Levantarlas en **un solo RFI numerado**, para que las respuestas queden como registro:

1. **Conflicto de alimentador:** unifilar E1.0 dice 3#6 en 1″; tablero A dice 40/2 con #8. **No es el mismo conductor** — define si el electricista tiene que volver a jalar.
2. **LCC 319–326:** 8 filas `LED DIM` sin watts ni descripción. ¿Marcadores o cargas eliminadas en value engineering?
3. **Cuadro de transformadores X20/X21/X22 en blanco** en todas sus columnas, y sin plano de iluminación de paisaje.
4. **Área climatizada:** arquitecto 7,146 pie² (A1.0) vs eléctrico 8,049 pie² (E1.0). **903 pie² de diferencia.**
5. **Cuarto 122 duplicado** — comedor y cava con el mismo número (A2.0A).
6. **Timbre y chime convencionales en la leyenda de E2.0** — quedan desplazados por el intercom Verkada. Confirmar si el circuito del chime se abandona.
7. Rótulos equivocados: E3.0/E3.1 dicen *"WATER PLAN"*, E2.0 dice *"SECOND FLOOR"* siendo nivel 1, ID-1R dice *"SECOND FLOOR"* siendo nivel 1. **El juego no está revisado a detalle — verifiquen todo contra la planta, no contra el rótulo.**

---

## Fuentes consultadas sobre Verkada

Los datos de licenciamiento, almacenamiento e integración de §6 se verificaron el 28/08/2026 contra:

- [Verkada — Manage Your Licenses (Command)](https://help.verkada.com/command/licensing/manage-your-licenses) — licencia por dispositivo, vencimiento sincronizado por organización, 30 días de gracia, los equipos siguen grabando al perder Command
- [Verkada — Integration Partners](https://www.verkada.com/integrations/partners/) — lista de socios; **no aparecen Crestron, Control4, Savant ni Lutron**
- [Verkada — Documentación de producto](https://www.verkada.com/docs/) — familias y prefijos de modelo (CB/CD/CM/CF/CP/CH/CY, AC/AD/AF/AL, TD/TS, BP/BE/BK/BR, SV)
- [HTS — Verkada Pricing Guide 2026](https://www.hts.pro/post/verkada-pricing-complete-guide-2026) — plazos de 1/5/10 años, almacenamiento a bordo sin NVR, precios solo vía socio autorizado

🟠 **Los números de parte y los presupuestos PoE por modelo hay que confirmarlos con el rep de Verkada antes de cerrar el diseño.** Las familias son estables; los modelos dentro de cada familia cambian.

---

*Cada cantidad está trazada a una hoja o marcada como propuesta. No se inventó ninguna cantidad que no se pueda verificar en un plano.*
