<!-- obsidian --><h1 data-heading="Manual de la localización de Venezuela (Odoo 19)">Manual de la localización de Venezuela (Odoo 19)</h1>
<p>Guía funcional de una localización venezolana completa sobre Odoo 19: plan de<br>
cuentas VEN-NIF, IVA y sus libros, retenciones de IVA e ISLR, IGTF, impuesto<br>
municipal, facturación con requisitos de forma, máquina fiscal, POS en<br>
bolívares y nómina LOTTT con sus parafiscales.</p>
<p>El fundamento normativo de cada cálculo está en<br>
<strong><a class="internal-link" href="Basamento legal — Nómina y parafiscales de Venezuela" data-href="Basamento legal — Nómina y parafiscales de Venezuela" aria-label="Basamento legal — Nómina y parafiscales de Venezuela" data-tooltip-position="top">Basamento-Legal-Nomina-Venezuela</a></strong>.</p>
<h2 data-heading="1. Arquitectura de la suite">1. Arquitectura de la suite</h2>
<p>Trece módulos con una raíz común (el plan de cuentas) y un metamódulo que<br>
instala y audita el conjunto:</p>

Módulo | Qué resuelve
-- | --
chart | Plan de cuentas de 6 dígitos (VEN-NIF), impuestos de IVA y base de Sujeto Pasivo Especial (SPE)
invoice_format | Requisitos de forma de la factura: N° de control, marca (E) de exentos, fecha/hora legal, equivalente en Bs, datos de imprenta autorizada
fiscal_books | Libros de Compras y Ventas del IVA (Reglamento LIVA arts. 70-78) en XLSX
einvoice | Emisión por imprenta digital autorizada (PA SNAT/2024/000102)
fiscal_printer | Factura fiscal, NC, Reporte X y Cierre Z en máquinas fiscales vía bridge local
pos_bs | Bs exactos y referencia del pago móvil/punto de venta; denomina el cobro del cierre POS en VES para conciliar 1:1 contra el banco
wh_iva | Retención de IVA en ambas direcciones: sujeto retenido y agente de retención (PA SNAT/2025/000054)
wh_islr | Retenciones de ISLR (Decreto 1.808): conceptos, Unidad Tributaria, comprobantes y XML mensual SENIAT
igtf | IGTF: débito propio en pagos en divisas y percepción como SPE
municipal | Impuesto municipal sobre ingresos brutos y su asiento de provisión
payroll | Nómina LOTTT: IVSS, RPE, FAOV, INCES, ISLR (AR-I), CEPP, cestaticket, prestaciones, finiquito y declaraciones
compliance | Instala la suite fiscal completa más el audit log, con las reglas de auditoría creadas y suscritas


<h3 data-heading="3.2 Frecuencia de pago y prorrateo">3.2 Frecuencia de pago y prorrateo</h3>
<p>La fracción de mes que aporta cada período es <strong><code>ratio = 12 / pagos_al_año</code></strong>:<br>
mensual 1,0 (12 pagos), quincenal 0,5 (24) y semanal <strong>12/52</strong> (52). Así<br>
<code>ratio × pagos_al_año == 12</code> y los topes mensuales, el cestaticket y el CEPP<br>
cierran el año exacto.</p>
<blockquote>
<p>⚠️ El <code>7/30</code> que usan muchas hojas de cálculo para la semana anualiza 12,13<br>
meses y <strong>sobrepaga ~1,1 %</strong>. <code>bi-weekly</code> (26 pagos) no es lo mismo que<br>
quincenal (24): si se soporta, su ratio es 12/26.</p>
</blockquote>
<h3 data-heading="3.3 Cotizaciones y aportes">3.3 Cotizaciones y aportes</h3>
<ul>
<li><strong>IVSS</strong>: la cotización es <strong>semanal por lunes del período</strong> (4 o 5 al mes),<br>
no un porcentaje plano mensual: <code>(base mensual topada × 12/52) × tasa × lunes</code>.<br>
Tope 5 salarios mínimos. La clase de riesgo (9/10/11 %) la asigna el IVSS al<br>
inscribir: parametrizar por compañía, nunca asumir el mínimo.</li>
<li><strong>RPE</strong>: 0,5 % trabajador / 2 % patrono, tope 10 salarios mínimos.</li>
<li><strong>FAOV</strong>: 1 % + 2 % sobre salario <strong>integral</strong>, sin tope. La alícuota de bono<br>
vacacional del año en curso es <code>15 + años cumplidos</code> (tope 30).</li>
<li><strong>INCES</strong>: 2 % patronal sobre salario normal (solo con 5+ trabajadores) con<br>
devengo mensual y pago trimestral; ½ % retenido al trabajador sobre las<br>
utilidades efectivamente pagadas.</li>
<li><strong>ISLR</strong>: porcentaje autodeterminado por el trabajador en su AR-I, versionado<br>
por fecha en la ficha (revisiones de marzo, junio, septiembre y diciembre).</li>
<li><strong>CEPP</strong>: 9 % sobre el total de pagos con <strong>piso por trabajador en USD</strong>. El<br>
piso es mensual por trabajador: aplicarlo por recibo prorratea y sobre-declara<br>
en un mes con nómina regular baja más pago de utilidades. El soporte de la<br>
Forma 19 debe agregar por <strong>trabajador-mes de pago</strong> y mostrar la diferencia<br>
contra lo devengado recibo a recibo.</li>
</ul>
<h3 data-heading="3.4 Pasivos laborales">3.4 Pasivos laborales</h3>
<ul>
<li><strong>Provisión mensual</strong>: utilidades 2,5 d + vacaciones 1,25 d + bono vacacional<br>
1,25 d sobre salario normal diario; garantía de <strong>15 días por trimestre de<br>
servicio</strong> (contado desde el aniversario de ingreso, no por trimestre natural)<br>
más 2 días por año desde el segundo, sobre salario integral diario.</li>
<li><strong>Intereses</strong> (art. 143) sobre el saldo de garantía al inicio del mes, con la<br>
tasa promedio BCV publicada mensualmente. En fideicomiso los genera el fondo:<br>
la corrida no los devenga.</li>
<li><strong>Libro de garantía</strong> (arts. 142-144) con abonos, días adicionales, intereses,<br>
anticipos (tope 75 % del saldo) y cierre por liquidación. Los saldos previos a<br>
la puesta en marcha se cargan como una línea manual de apertura.</li>
<li><strong>Finiquito</strong> (art. 142.d, literal): <code>MAX(garantía depositada + trimestre en curso, retroactivo de 30 días por año)</code> con la fracción <strong>superior</strong> a seis<br>
meses contada como año completo, <strong>más</strong> los intereses —que se pagan aparte y<br>
no compiten en el máximo— más las fracciones de vacaciones, bono y utilidades.<br>
El derecho al depósito del trimestre nace al <strong>iniciarlo</strong>, así que el<br>
trimestre en curso se paga aunque no esté provisionado.</li>
</ul>
<h3 data-heading="3.5 Bonos no salariales y compensación al cese">3.5 Bonos no salariales y compensación al cese</h3>
<p>La Sala de Casación Social ha sostenido que los bonos periódicos en divisas con<br>
<strong>fin social</strong> —complemento del beneficio de alimentación, ayuda o bono de<br>
retención— tienen carácter <strong>no remunerativo</strong> (art. 105.2 LOTTT) aunque sean<br>
regulares y desproporcionados frente al salario básico<br>
(<a href="https://historico.tsj.gob.ve/decisiones/scs/noviembre/349820-523-131125-2025-24-058.HTML" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://historico.tsj.gob.ve/decisiones/scs/noviembre/349820-523-131125-2025-24-058.HTML" data-tooltip-position="top">SCS 523 del 13-11-2025</a>).<br>
Consecuencias de modelado:</p>
<ul>
<li>Conviene un concepto propio para el <strong>complemento de alimentación</strong>, que siga<br>
al cestaticket en todo (fuera del bruto y del neto, mismas cuentas, sin<br>
incidencia salarial) y solo integre la base del CEPP.</li>
<li>Un bono no salarial genérico puede mantener el gravamen de ISLR como<br>
dirección conservadora: la sentencia es doctrina <strong>laboral</strong>, no tributaria.</li>
<li>El <strong>fin social debe estar documentado</strong> en el expediente del trabajador. Sin<br>
causa social comprobable, el riesgo de recalificación del art. 104 sigue vivo<br>
y la carga probatoria es del patrono.</li>
<li>La misma sentencia reitera que los <strong>pagos extraordinarios al cese</strong> son<br>
compensables contra las acreencias laborales (arts. 1331-1335 del Código<br>
Civil). Al modelar esa compensación, el tope es la <strong>concurrencia</strong>: el neto<br>
del finiquito no puede quedar negativo, porque cobrarle al trabajador por<br>
nómina choca con la irrenunciabilidad (art. 19 LOTTT).</li>
</ul>
<h2 data-heading="4. Reportes y declaraciones">4. Reportes y declaraciones</h2>
<p>Los portales venezolanos cambian de formato sin aviso. Estrategia recomendada:<br>
<strong>generar soportes con los montos exactos para transcribir</strong>, y dejar los TXT<br>
oficiales para cuando exista una planilla real contra la cual validar el layout.</p>
<ul>
<li><strong>Recibo de pago art. 106 LOTTT</strong>, bimonetario (moneda de cuenta + contravalor<br>
en Bs a la tasa congelada).</li>
<li><strong>Soportes de declaración</strong> en un libro multi-hoja por período: IVSS (semanal<br>
topado y por lunes), FAOV (integral, 1 % + 2 %), INCES (2 % mensual y ½ % de<br>
utilidades), CEPP por trabajador-mes, headcount trimestral, altas y bajas, y<br>
libro de horas extra con alerta al superar las 100 h/año.</li>
<li><strong>AR-C anual</strong> por trabajador (Decreto 1.808 art. 24), a entregar antes del<br>
31 de enero, siguiendo el criterio de lo <strong>pagado</strong>.</li>
<li><strong>Estado de cuenta de prestaciones</strong> por trabajador, imprimible.</li>
</ul>
<h2 data-heading="5. Puesta en marcha — lista de verificación">5. Puesta en marcha — lista de verificación</h2>
<ol>
<li>Instalar <code>chart</code> y fijar la moneda funcional de la compañía.</li>
<li>Cargar la tasa BCV (histórica y diaria) antes de calcular cualquier documento.</li>
<li>Datos de registro patronal: números IVSS, FAOV/BANAVIH e INCES, clase de<br>
riesgo, condición de aportante INCES (5+ trabajadores).</li>
<li>Política de la compañía: días de utilidades (30-120), días de bono vacacional<br>
(15-30), destino de la garantía de prestaciones y criterio de base del CEPP.</li>
<li>Revisar los parámetros legales vigentes (salario mínimo, cestaticket, UT,<br>
piso IMI) contra la Gaceta antes del primer cierre.</li>
<li><strong>Diario de nómina con cuenta por defecto</strong> (p. ej. ganancia por redondeo):<br>
el motor ajusta ahí los centavos por línea del asiento.</li>
<li>Marcar como conciliables las cuentas de netos por pagar y de cuentas por<br>
cobrar a empleados.</li>
<li>Contrato de cada trabajador: sueldo <strong>por período de pago</strong>, frecuencia,<br>
porcentaje del AR-I, fecha de ingreso y beneficios asignados.</li>
<li><strong>Criterio de salida</strong>: cuadrar un período completo contra el cálculo del<br>
contador antes de operar en vivo.</li>
</ol>
<h2 data-heading="6. Notas de operación">6. Notas de operación</h2>
<ul>
<li><strong>El sueldo del contrato es el monto por período de pago</strong>, no el mensual: un<br>
trabajador quincenal de 500/mes se carga como 250. Los cálculos mensualizan<br>
con el ratio del período.</li>
<li><strong>Todo cambio del mapeo de cuentas exige subir la versión y traer su script de<br>
migración</strong>: el <code>post_init_hook</code> no corre en un <code>-u</code>. Y el hook debe alcanzar<br>
también a las compañías que operan la localización sobre otro plan de cuentas<br>
(mapeadas a mano), o cada actualización dejará las reglas nuevas sin cuentas y<br>
sus líneas caerán en silencio al asiento de ajuste.</li>
<li><strong>Registrar la ausencia de vacaciones</strong> en el período regular para no duplicar<br>
el sueldo de esos días.</li>
<li><strong>El pago de utilidades debita la provisión</strong>, no el gasto: este ya se devengó<br>
mes a mes.</li>
<li><strong>Tasa BCV</strong>: automatizable desde APIs públicas con guardas anti-salto y<br>
fallback a scraping del BCV. Salario mínimo, cestaticket, UT y piso IMI <strong>no<br>
tienen API</strong>: monitoreo de Gaceta con aviso a un humano, que es quien escribe<br>
el parámetro. Un scraper no debe escribir parámetros legales.</li>
</ul># Manual de la localización de Venezuela (Odoo 19)

Guía funcional de una localización venezolana completa sobre Odoo 19: plan de
cuentas VEN-NIF, IVA y sus libros, retenciones de IVA e ISLR, IGTF, impuesto
municipal, facturación con requisitos de forma, máquina fiscal, POS en
bolívares y nómina LOTTT con sus parafiscales.

El fundamento normativo de cada cálculo está en
**[[Basamento legal — Nómina y parafiscales de Venezuela|[Basamento-Legal-Nomina-Venezuela](https://github.com/OCA/l10n-venezuela/wiki/Basamento%20legal%20%E2%80%94%20N%C3%B3mina%20y%20parafiscales%20de%20Venezuela)]]**.

## 1. Arquitectura de la suite

Trece módulos con una raíz común (el plan de cuentas) y un metamódulo que
instala y audita el conjunto:

| Módulo | Qué resuelve |
|---|---|
| `chart` | Plan de cuentas de 6 dígitos (VEN-NIF), impuestos de IVA y base de Sujeto Pasivo Especial (SPE) |
| `invoice_format` | Requisitos de forma de la factura: N° de control, marca (E) de exentos, fecha/hora legal, equivalente en Bs, datos de imprenta autorizada |
| `fiscal_books` | Libros de Compras y Ventas del IVA (Reglamento LIVA arts. 70-78) en XLSX |
| `einvoice` | Emisión por imprenta digital autorizada (PA SNAT/2024/000102) |
| `fiscal_printer` | Factura fiscal, NC, Reporte X y Cierre Z en máquinas fiscales vía bridge local |
| `pos_bs` | Bs exactos y referencia del pago móvil/punto de venta; denomina el cobro del cierre POS en VES para conciliar 1:1 contra el banco |
| `wh_iva` | Retención de IVA en ambas direcciones: sujeto retenido y agente de retención (PA SNAT/2025/000054) |
| `wh_islr` | Retenciones de ISLR (Decreto 1.808): conceptos, Unidad Tributaria, comprobantes y XML mensual SENIAT |
| `igtf` | IGTF: débito propio en pagos en divisas y percepción como SPE |
| `municipal` | Impuesto municipal sobre ingresos brutos y su asiento de provisión |
| `payroll` | Nómina LOTTT: IVSS, RPE, FAOV, INCES, ISLR (AR-I), CEPP, cestaticket, prestaciones, finiquito y declaraciones |
| `compliance` | Instala la suite fiscal completa más el audit log, con las reglas de auditoría creadas y suscritas |

**Orden de instalación**: `chart` primero (todo depende de él), luego los
fiscales, y `payroll` al final (depende de `chart` y de `hr_payroll_account`).
`compliance` los arrastra a todos.

## 2. Principios de diseño

Cinco decisiones que conviene replicar en cualquier localización venezolana:

1. **Ningún parámetro legal en el código.** Tasas, topes, salario mínimo,
   cestaticket, UT y piso IMI viven en `hr.rule.parameter` +
   `hr.rule.parameter.value` versionados por fecha. Un cambio de Gaceta es una
   línea nueva con su vigencia, nunca un cambio de código ni un `-u`.
2. **Bimoneda con tasa congelada.** Todo se calcula y contabiliza en la moneda
   de la compañía y cada documento congela la tasa BCV de su fecha de pago.
   Reimprimir un período cerrado da el mismo resultado meses después.
   Nunca caer en 1:1 silencioso: sin tasa cargada, error visible.
3. **Banderas de base, no listas de conceptos.** Cada regla salarial declara a
   qué bases legales pertenece (salarial/cotizable, salario normal, base INCES,
   gravable ISLR, base CEPP). Las deducciones suman por bandera. Agregar un
   concepto nuevo es marcar sus banderas: ninguna regla de deducción se toca.
4. **Fallar fuerte antes que asumir.** Frecuencia de pago no soportada, tasa
   BCV ausente o moneda funcional inesperada abortan el cálculo. Un default
   silencioso produce recibos plausibles y equivocados.
5. **Criterios legales configurables, no cableados.** Donde la ley admite dos
   lecturas (p. ej. si la base del CEPP incluye los pagos no salariales), es un
   ajuste por compañía con su ayuda explicando el riesgo, y el mismo criterio
   debe regir el recibo *y* el soporte de la declaración.

## 3. Nómina — modelo funcional

### 3.1 Estructuras salariales

| Estructura | Uso | Notas |
|---|---|---|
| **Regular** | Nómina mensual, quincenal o semanal | Sueldo, bono nocturno, HE diurnas/nocturnas, feriados, comisiones, bonos no salariales, cestaticket |
| **Utilidades** | Aguinaldos (arts. 131-132) | Días por compañía o por entrada; base = promedio del salario normal del ejercicio |
| **Vacaciones** | Pago antes del disfrute (arts. 190-192, 195) | Base = salario normal del **mes anterior** (art. 121) |
| **Liquidación** | Finiquito (art. 142) | Neto a una cuenta propia de liquidaciones por pagar |

### 3.2 Frecuencia de pago y prorrateo

La fracción de mes que aporta cada período es **`ratio = 12 / pagos_al_año`**:
mensual 1,0 (12 pagos), quincenal 0,5 (24) y semanal **12/52** (52). Así
`ratio × pagos_al_año == 12` y los topes mensuales, el cestaticket y el CEPP
cierran el año exacto.

> ⚠️ El `7/30` que usan muchas hojas de cálculo para la semana anualiza 12,13
> meses y **sobrepaga ~1,1 %**. `bi-weekly` (26 pagos) no es lo mismo que
> quincenal (24): si se soporta, su ratio es 12/26.

### 3.3 Cotizaciones y aportes

- **IVSS**: la cotización es **semanal por lunes del período** (4 o 5 al mes),
  no un porcentaje plano mensual: `(base mensual topada × 12/52) × tasa × lunes`.
  Tope 5 salarios mínimos. La clase de riesgo (9/10/11 %) la asigna el IVSS al
  inscribir: parametrizar por compañía, nunca asumir el mínimo.
- **RPE**: 0,5 % trabajador / 2 % patrono, tope 10 salarios mínimos.
- **FAOV**: 1 % + 2 % sobre salario **integral**, sin tope. La alícuota de bono
  vacacional del año en curso es `15 + años cumplidos` (tope 30).
- **INCES**: 2 % patronal sobre salario normal (solo con 5+ trabajadores) con
  devengo mensual y pago trimestral; ½ % retenido al trabajador sobre las
  utilidades efectivamente pagadas.
- **ISLR**: porcentaje autodeterminado por el trabajador en su AR-I, versionado
  por fecha en la ficha (revisiones de marzo, junio, septiembre y diciembre).
- **CEPP**: 9 % sobre el total de pagos con **piso por trabajador en USD**. El
  piso es mensual por trabajador: aplicarlo por recibo prorratea y sobre-declara
  en un mes con nómina regular baja más pago de utilidades. El soporte de la
  Forma 19 debe agregar por **trabajador-mes de pago** y mostrar la diferencia
  contra lo devengado recibo a recibo.

### 3.4 Pasivos laborales

- **Provisión mensual**: utilidades 2,5 d + vacaciones 1,25 d + bono vacacional
  1,25 d sobre salario normal diario; garantía de **15 días por trimestre de
  servicio** (contado desde el aniversario de ingreso, no por trimestre natural)
  más 2 días por año desde el segundo, sobre salario integral diario.
- **Intereses** (art. 143) sobre el saldo de garantía al inicio del mes, con la
  tasa promedio BCV publicada mensualmente. En fideicomiso los genera el fondo:
  la corrida no los devenga.
- **Libro de garantía** (arts. 142-144) con abonos, días adicionales, intereses,
  anticipos (tope 75 % del saldo) y cierre por liquidación. Los saldos previos a
  la puesta en marcha se cargan como una línea manual de apertura.
- **Finiquito** (art. 142.d, literal): `MAX(garantía depositada + trimestre en
  curso, retroactivo de 30 días por año)` con la fracción **superior** a seis
  meses contada como año completo, **más** los intereses —que se pagan aparte y
  no compiten en el máximo— más las fracciones de vacaciones, bono y utilidades.
  El derecho al depósito del trimestre nace al **iniciarlo**, así que el
  trimestre en curso se paga aunque no esté provisionado.

### 3.5 Bonos no salariales y compensación al cese

La Sala de Casación Social ha sostenido que los bonos periódicos en divisas con
**fin social** —complemento del beneficio de alimentación, ayuda o bono de
retención— tienen carácter **no remunerativo** (art. 105.2 LOTTT) aunque sean
regulares y desproporcionados frente al salario básico
([[SCS 523 del 13-11-2025](https://historico.tsj.gob.ve/decisiones/scs/noviembre/349820-523-131125-2025-24-058.HTML)](https://historico.tsj.gob.ve/decisiones/scs/noviembre/349820-523-131125-2025-24-058.HTML)).
Consecuencias de modelado:

- Conviene un concepto propio para el **complemento de alimentación**, que siga
  al cestaticket en todo (fuera del bruto y del neto, mismas cuentas, sin
  incidencia salarial) y solo integre la base del CEPP.
- Un bono no salarial genérico puede mantener el gravamen de ISLR como
  dirección conservadora: la sentencia es doctrina **laboral**, no tributaria.
- El **fin social debe estar documentado** en el expediente del trabajador. Sin
  causa social comprobable, el riesgo de recalificación del art. 104 sigue vivo
  y la carga probatoria es del patrono.
- La misma sentencia reitera que los **pagos extraordinarios al cese** son
  compensables contra las acreencias laborales (arts. 1331-1335 del Código
  Civil). Al modelar esa compensación, el tope es la **concurrencia**: el neto
  del finiquito no puede quedar negativo, porque cobrarle al trabajador por
  nómina choca con la irrenunciabilidad (art. 19 LOTTT).

## 4. Reportes y declaraciones

Los portales venezolanos cambian de formato sin aviso. Estrategia recomendada:
**generar soportes con los montos exactos para transcribir**, y dejar los TXT
oficiales para cuando exista una planilla real contra la cual validar el layout.

- **Recibo de pago art. 106 LOTTT**, bimonetario (moneda de cuenta + contravalor
  en Bs a la tasa congelada).
- **Soportes de declaración** en un libro multi-hoja por período: IVSS (semanal
  topado y por lunes), FAOV (integral, 1 % + 2 %), INCES (2 % mensual y ½ % de
  utilidades), CEPP por trabajador-mes, headcount trimestral, altas y bajas, y
  libro de horas extra con alerta al superar las 100 h/año.
- **AR-C anual** por trabajador (Decreto 1.808 art. 24), a entregar antes del
  31 de enero, siguiendo el criterio de lo **pagado**.
- **Estado de cuenta de prestaciones** por trabajador, imprimible.

## 5. Puesta en marcha — lista de verificación

1. Instalar `chart` y fijar la moneda funcional de la compañía.
2. Cargar la tasa BCV (histórica y diaria) antes de calcular cualquier documento.
3. Datos de registro patronal: números IVSS, FAOV/BANAVIH e INCES, clase de
   riesgo, condición de aportante INCES (5+ trabajadores).
4. Política de la compañía: días de utilidades (30-120), días de bono vacacional
   (15-30), destino de la garantía de prestaciones y criterio de base del CEPP.
5. Revisar los parámetros legales vigentes (salario mínimo, cestaticket, UT,
   piso IMI) contra la Gaceta antes del primer cierre.
6. **Diario de nómina con cuenta por defecto** (p. ej. ganancia por redondeo):
   el motor ajusta ahí los centavos por línea del asiento.
7. Marcar como conciliables las cuentas de netos por pagar y de cuentas por
   cobrar a empleados.
8. Contrato de cada trabajador: sueldo **por período de pago**, frecuencia,
   porcentaje del AR-I, fecha de ingreso y beneficios asignados.
9. **Criterio de salida**: cuadrar un período completo contra el cálculo del
   contador antes de operar en vivo.

## 6. Notas de operación

- **El sueldo del contrato es el monto por período de pago**, no el mensual: un
  trabajador quincenal de 500/mes se carga como 250. Los cálculos mensualizan
  con el ratio del período.
- **Todo cambio del mapeo de cuentas exige subir la versión y traer su script de
  migración**: el `post_init_hook` no corre en un `-u`. Y el hook debe alcanzar
  también a las compañías que operan la localización sobre otro plan de cuentas
  (mapeadas a mano), o cada actualización dejará las reglas nuevas sin cuentas y
  sus líneas caerán en silencio al asiento de ajuste.
- **Registrar la ausencia de vacaciones** en el período regular para no duplicar
  el sueldo de esos días.
- **El pago de utilidades debita la provisión**, no el gasto: este ya se devengó
  mes a mes.
- **Tasa BCV**: automatizable desde APIs públicas con guardas anti-salto y
  fallback a scraping del BCV. Salario mínimo, cestaticket, UT y piso IMI **no
  tienen API**: monitoreo de Gaceta con aviso a un humano, que es quien escribe
  el parámetro. Un scraper no debe escribir parámetros legales.