# Basamento legal: nómina y parafiscales de Venezuela

> **Material de referencia de la comunidad.** Esta página recoge la base
> normativa (Gaceta Oficial, jurisprudencia y portales de declaración) de la
> nómina y los parafiscales venezolanos. Es independiente de cualquier
> implementación: sirve igual sea cual sea la arquitectura de módulos que la
> comunidad acuerde. Correcciones y aportes son bienvenidos.

Referencia normativa para implementar nómina venezolana en Odoo: conceptos,
tasas, bases, topes, plazos, portales de declaración y fundamento en Gaceta
Oficial, con el nivel de confianza de cada dato.

> **Fecha de corte: 2026-07-24** (actualizaciones jurisprudenciales hasta
> 2026-08). Venezuela cambia parámetros por decreto y por anuncio del
> Ejecutivo sin Gaceta: **verifique los montos volátiles antes de cada
> cierre** (§2). Este documento es material técnico de referencia, no
> asesoría legal.

## Las tres bases salariales (regla de oro del diseño)

Todo el modelo de datos gira alrededor de tres bases distintas por trabajador:

| Base | Definición | Alimenta |
|---|---|---|
| **Salario normal** (art. 104 LOTTT) | Devengo regular y permanente, sin HE ni accidentales | IVSS, RPE, INCES 2%, ISLR, vacaciones, bono vacacional |
| **Salario integral** (art. 122 LOTTT) | Normal + alícuota de utilidades + alícuota de bono vacacional | FAOV, prestaciones sociales |
| **Total de pagos** (salarial + no salarial) | Todo lo pagado, incluido cestaticket y bonos en divisas | CEPP 9% (con piso IMI en USD) |

Implicación práctica: en Odoo, marcar cada regla salarial con banderas de
pertenencia a base (una por base) y derivar las deducciones de esas banderas,
en lugar de enumerar conceptos en cada regla de deducción.

## 1. TABLA MAESTRA DE CONCEPTOS DE NÓMINA

> Convención de tipos: **AP** = aporte patronal · **DT** = deducción al trabajador · **AS** = asignación (pago al trabajador) · **PR** = provisión contable · **RF** = retención por cuenta de terceros.

| # | Concepto | Tipo | Tasa / Fórmula | Base | Tope | Periodicidad | Fundamento legal | Portal de pago | Confianza |
|---|----------|------|----------------|------|------|--------------|------------------|----------------|-----------|
| 1 | **IVSS (SSO) — patronal** | AP | 9% / 10% / 11% según clase de riesgo asignada por el IVSS (comercio/servicios ≈ mínimo; manufactura/transporte ≈ medio; minería/petróleo/construcción pesada ≈ máximo). Causación semanal: `(salario mensual × 12/52) × tasa × nº lunes del mes (4 o 5)` | Salario **NORMAL** (art. 104 LOTTT). Diarios: monto × 7 | 5 salarios mínimos = **Bs. 650,00** (SM Bs. 130) | Mensual (factura por lunes del mes) | LSS reforma 2012 (G.O. 39.912, 30-04-2012) art. 66; RGLSS (tasas citadas como art. 109/192; tope art. 98) | TIUNA (autoliquidacionv2.ivss.gob.ve) | ✅ Alta (verificado) |
| 2 | **IVSS (SSO) — trabajador** | DT | **4% fijo** (no varía por riesgo). Misma fórmula semanal/lunes | Salario normal | Bs. 650,00 (5 SM) | Por nómina; entero mensual | LSS art. 66 + RGLSS arts. 98-100. Regla: si no se retiene AL pagar el salario, pasa a cargo del patrono | TIUNA (misma factura) | ✅ Alta (verificado) |
| 3 | **RPE (Paro Forzoso) — patronal** | AP | **2,0%** (80% de la cotización total 2,50%) | Salario normal del **mes inmediatamente anterior** | 10 SM = **Bs. 1.300,00** (piso: 1 SM) | Mensual (primeros 5 días hábiles) | Ley de Régimen Prestacional de Empleo (G.O. 38.281, 27-09-2005) art. 46; techo LOSSS art. 116 | TIUNA (misma factura que SSO) | ✅ Alta (verificado) |
| 4 | **RPE — trabajador** | DT | **0,5%** (20% de 2,50%) | Salario normal mes anterior | Bs. 1.300,00 | Por nómina; entero mensual | LRPE art. 46 | TIUNA | ✅ Alta (verificado) |
| 5 | **FAOV — patronal** | AP | **2%** (2/3 del ahorro total 3%) | Salario **INTEGRAL** (art. 122 LOTTT: normal + alícuotas utilidades + bono vacacional) | **SIN TOPE** (TSJ-SC 1771 del 28-11-2011: no es tributo, es ahorro, imprescriptible) | Mensual — depósito en los primeros 5 días hábiles; la planilla se ANULA si no se paga en 5 días hábiles de generada (2025) | Ley Rég. Prestacional de Vivienda y Hábitat reformada, **G.O. 6.805 Ext. del 01-05-2024** (corrección verificada), arts. 33-34 | FAOV en Línea — BANAVIH (faovenlinea.banavih.gob.ve) | ✅ Alta (verificado vs. texto de Gaceta) |
| 6 | **FAOV — trabajador** | DT | **1%** (1/3 del 3%) | Salario integral | Sin tope | Mensual | Ídem art. 33 | BANAVIH (deposita el patrono el 3% completo) | ✅ Alta (verificado) |
| 7 | **INCES — patronal** | AP | **2%** | Salario **NORMAL** mensual. EXCLUYE utilidades, horas extra, remuneraciones accidentales (jurisprudencia SPA pacífica). Solo entidades con **5+ trabajadores** (0-4: declarar en cero) | Sin tope. Piso operativo portal: ≈10 EUR/mes/trabajador a tasa BCV (regla del sistema, sin Gaceta — confirmar) | **Trimestral** — 5 días siguientes al cierre de cada trimestre civil | Decreto-Ley INCES N° 1.414 (G.O. 6.155 Ext., 19-11-2014) art. 49 num. 1 | INCES-SIGAT (inces.sigat.net) desde 2025 | ✅ Alta (verificado) |
| 8 | **INCES — trabajador (½% utilidades)** | DT | **0,5%** del total PAGADO por utilidades/aguinaldos/bonif. fin de año | Utilidades efectivamente pagadas (única incidencia de utilidades en INCES) | Sin tope | Anual (al pagar utilidades); enterar dentro de los **10 días** siguientes al pago | **Art. 50** del Decreto-Ley INCES 2014 (⚠️ corrección de la verificación: NO art. 49.2) | INCES-SIGAT (declaración separada del 2%) | ✅ Alta (verificado) |
| 9 | **ISLR — retención sobre sueldos (AR-I)** | DT | % variable autodeterminado por el trabajador en el **AR-I** (Tarifa 1: 6%→34% progresiva con sustraendos). Sin AR-I: el patrono determina el % (solo rebaja 10 UT) y lo informa por escrito | Salario **NORMAL** estimado anual (sent. SC 301/2007, ratif. 499/2016) menos desgravámenes (único: 774 UT) y rebajas (10 UT + cargas) | Sin tope; marginal máx. 34%. Umbral: solo si estimado anual > **1.000 UT = Bs. 43.000** | Por nómina; revisión AR-I en marzo, junio, septiembre, diciembre; entero mensual (ordinarios: 10 primeros días continuos; SPE: calendario por RIF) | Decreto 1.808 (G.O. 36.203, 12-05-1997) arts. 2-7, 21, 24; LISLR arts. 31, 50, 59-61 | Portal SENIAT (declaraciones.seniat.gob.ve) | ✅ Alta |
| 10 | **CEPP — Contribución Especial de Protección de Pensiones** | AP | **9%** (ley permite hasta 15%; fijado por Decreto 4.952, G.O. 42.880 del 16-05-2024) | **TOTAL de pagos**: salario + bonificaciones NO salariales (cestaticket, bono de guerra, bonos en divisas a tasa BCV del día de pago). **Base ≠ IVSS** | Sin tope máximo. **Piso por trabajador: USD 240** a tasa BCV (IMI desde mayo 2026) | Mensual, según calendario propio 2026 por terminal RIF (Prov. SNAT/2025/000093, G.O. 43.273 del 09-12-2025) | Ley de Protección de las Pensiones (G.O. 6.806 Ext., 08-05-2024) arts. 6-8; Prov. SNAT/2024/000042 | SENIAT — Forma 19 "DPP" (solo RIF J). Deber adicional: informe TRIMESTRAL de headcount | ✅ Alta (verificado) |
| 11 | **Prestaciones sociales — garantía trimestral** | PR | **15 días de salario/trimestre** + **2 días adicionales/año** desde el 2° año (acumulativo, tope 30 días adicionales) | Último salario **INTEGRAL** del trimestre (adicionales: integral promedio del año) | Adicionales: 30 días/año | Abono trimestral + anual | LOTTT (G.O. 6.076 Ext., 07-05-2012) arts. 142.a-b, 122, 143 | Fideicomiso bancario / Fondo Nacional / contabilidad del patrono (elección escrita del trabajador) | ✅ Alta |
| 12 | **Prestaciones — retroactivo al término** | PR | Liquidación = **MAX(garantía acumulada + intereses, 30 días × año de servicio × último salario integral diario)**. Fracción > 6 meses = año completo. Pago en 5 días tras terminación; mora = tasa activa BCV | Último salario integral | — | Al término | LOTTT art. 142.c-d-f, art. 128 | Pago directo | ✅ Alta |
| 13 | **Intereses sobre prestaciones** | PR | En contabilidad del patrono: tasa **PROMEDIO** activa/pasiva BCV. En fideicomiso: su rendimiento. Sin depósito donde eligió el trabajador: tasa **ACTIVA** BCV (sanción). Ref.: ene-2025 activa 59,12% / promedio 47,56% | Saldo acumulado de garantía | — | Cálculo mensual; pago anual al trabajador (o capitalización) | LOTTT art. 143; avisos mensuales BCV en G.O. (último identificado: N° 5.503, G.O. 43.322, 24-02-2026) | Nómina/abono anual | ✅ Alta |
| 14 | **Anticipos de prestaciones** | — | Hasta **75%** del saldo de garantía; solo vivienda, pensiones escolares, atención médica | Saldo de garantía | 75% | A solicitud | LOTTT art. 144 | — | ✅ Alta |
| 15 | **Utilidades** | AS/PR | **15% de beneficios líquidos**; mínimo **30 días**, máximo **120 días (4 meses)** de salario. Sin fines de lucro: bonif. fin de año mín. 30 días. Fracción: proporcional a meses completos | Salario promedio del ejercicio anual | 120 días | Anual: anticipo mín. 30 días en 1ª quincena de diciembre; definitiva a 2 meses del cierre fiscal | LOTTT arts. 131-132 | Nómina | ✅ Alta |
| 16 | **Vacaciones (disfrute y pago)** | AS | **15 días hábiles** + 1 día hábil/año adicional → fórmula: `15 + MIN(años-1, 15)` | Salario **NORMAL** del mes anterior al disfrute; feriados/descansos dentro del período se pagan aparte | 30 días hábiles | Anual (aniversario); fraccionadas al terminar (art. 196) | LOTTT arts. 190, 121, 195-196 | Nómina (pago ANTES del disfrute) | ✅ Alta |
| 17 | **Bono vacacional** | AS | **15 días** + 1 día/año → `15 + MIN(años-1, 15)` | Salario normal | 30 días | Anual, al momento del disfrute | LOTTT art. 192 | Nómina | ✅ Alta |
| 18 | **Cestaticket Socialista** | AS (no salarial) | **USD 40/mes × tasa BCV del día de pago** (criterio TSJ-SCS 712 del 19-12-2024; última Gaceta: Bs 1.000, G.O. 6.746 del 01-05-2023 — el USD 40 NO tiene Gaceta) | Monto fijo/trabajador (30 días/mes), independiente del salario | Sin incidencia salarial: excluido de prestaciones, utilidades, vacaciones, IVSS/RPE/FAOV/INCES. **SÍ entra en base CEPP** | Mensual | Decreto-Ley Cestaticket (Decreto 2.066, G.O. 6.219 Ext. 2015); SCS 712/2024; anuncio Ejecutivo 30-04-2026 | Efectivo/transferencia/tarjeta (identificado como beneficio de alimentación) | ✅ Alta |
| 19 | **Bono nocturno** | AS | Recargo **30%**: `valor_hora × 1,30` (jornada 7:00pm-5:00am) | Salario normal por hora diurna equivalente | — | Por nómina | LOTTT art. 117 | Nómina | ✅ Alta |
| 20 | **Horas extra diurnas** | AS | Recargo **50%**: `valor_hora × 1,50` | Salario normal/hora | **10 h/semana, 100 h/año**; jornada diaria máx. 10 h. Requiere autorización Inspectoría + registro obligatorio | Por nómina | LOTTT arts. 118, 178, 182-183 | Nómina | ✅ Alta |
| 21 | **Horas extra nocturnas** | AS | Recargos acumulados: `valor_hora × 1,30 × 1,50 = 1,95×` | Salario normal/hora | Ídem #20 | Por nómina | LOTTT arts. 117-118 | Nómina | ✅ Alta |
| 22 | **Feriado/domingo trabajado** | AS | Salario del día + recargo **50%** por el trabajo = **1,5× adicional** al día ya incluido en el mensual. Si además era su día de descanso y trabajó ≥4h: día compensatorio completo (<4h: medio día) | Salario normal diario | — | Por nómina | LOTTT arts. 119-120, 184, 188 | Nómina | ✅ Alta |
| 23 | **Feriados remunerados no trabajados** | AS | Calendario: domingos; 01-ene; lun-mar Carnaval; Jue-Vie Santos; 01-may; 24/25/31-dic; 19-abr, 24-jun, 05-jul, 24-jul, 12-oct; + regionales (máx. 3). ⚠️ Los feriados BANCARIOS (SUDEBAN) NO aplican a empresas no bancarias | Salario normal | — | Anual (calendario) | LOTTT art. 184; Ley de Fiestas Nacionales | — | ✅ Alta |
| 24 | **Licencia de maternidad** | AS | 6 semanas prenatal + 20 postnatal = **26 semanas** remuneradas; lactancia 2 descansos diarios; fuero maternal 2 años postparto | Salario normal (IVSS paga indemnización 66,66% a cotizantes; patrono complementa en la práctica) | — | Por evento | LOTTT arts. 336, 338, 345-346, 335, 420.1 | Nómina + IVSS | ✅ Alta |
| 25 | **Licencia de paternidad** | AS | **14 días continuos** remunerados; fuero paternal 2 años | Salario normal | — | Por evento | LOTTT art. 339, 420.2; Ley Protección de las Familias art. 9 | Nómina | ✅ Alta |
| 26 | **Retención judicial por manutención** | RF | % o monto fijo **según oficio judicial** (referencia LOPNNA: hasta 50% del ingreso). Única excepción a la inembargabilidad del salario | Salario y créditos laborales (incluye liquidación si el oficio lo ordena) | Lo que fije el juez | Por nómina mientras rija la orden | LOTTT arts. 152-154; LOPNNA arts. 365-369, 521 | Entero al beneficiario/tribunal | 🟡 Media |
| 27 | **"INAMUJER"** | — | **NO EXISTE como deducción/aporte legal.** No crear rubro salvo instrucción expresa del cliente con Gaceta específica | — | — | — | Sin base legal (verificado contra LOTTT, leyes parafiscales, PwC, Galac, Temis) | — | ✅ Alta (negativo) |
| 28 | **Inamovilidad laboral (contexto)** | — | Prohibido despedir/trasladar/desmejorar sin calificación de la Inspectoría, **01-01-2025 al 31-12-2026** (excepto dirección y temporeros) | — | — | — | Decreto 5.070 (G.O. 6.868 Ext., 27-12-2024); LOTTT arts. 422 ss. | — | ✅ Alta |
| 29 | **Sanciones/mora IVSS (para cuentas de gasto)** | — | Interés de mora **1% mensual**; multas 10-100 UT/trabajador; no enterar retenido: 5 UT/**trabajador**/semana (tope 52 sem.) + cierre hasta 5 días; pérdida de Solvencia Laboral | Cotizaciones adeudadas | — | Por mes de atraso | LSS reforma 2012 arts. 86-90; Decreto 4.248 Solvencia Laboral (G.O. 38.371, 03-02-2006) | Convenios de pago notariados IVSS | ✅ Alta (verificado) |
| 30 | **Sanciones ISLR agente de retención (referencia)** | — | No retener: 500%; retener de menos: 100%; entero tardío: 5%/día hasta 100 días + intereses; no enterar: hasta 1.000% + prisión | Tributo no retenido/enterado | — | Por infracción | COT 2020 (G.O. 6.507 Ext.) arts. 115, 121 | — | 🟡 Media |
| 31 | **Sanción CEPP** | — | Declaración omitida/tardía: multa **1.000 × tipo de cambio moneda de mayor valor BCV** (~EUR) por período | — | — | Por infracción | LPPSS + COT supletorio | — | ✅ Alta |

**Fuentes clave sección 1:** [portalseniat.com/calcular-ivss-inces-faov](https://portalseniat.com/calcular-ivss-inces-faov/) · [rodriguezc.com LSS Parte II](https://rodriguezc.com/20-claves-ley-seguro-social-de-venezuela-parte-ii/) · [asambleanacional.gob.ve LRPE](https://www.asambleanacional.gob.ve/leyes/sancionadas/ley-de-regimen-prestacional-de-empleo) · [G.O. 6.805 Ext. (PDF Travieso Evans)](https://www.traviesoevans.com/travieso/wp-content/uploads/gacetas/2024/05-mayo/2024-05-01-6805-extraordinario.pdf) · [galac.com aporte INCES nuevo portal](https://galac.com/galac-blog/aporte-inces-2-porciento-nuevo-portal/) · [lstributos.com utilidades INCES](https://www.lstributos.com/2025/11/utilidades-inces.html) · [naymaconsultores.com AR-I](https://naymaconsultores.com/planilla-ari-islr-sueldos-salarios-venezuela/) · [naymaconsultores.com Ley Pensiones](https://naymaconsultores.com/ley-de-proteccion-de-las-pensiones-como-afecta-a-su-empresa-en-venezuela/) · [finanzasdigital.com Decreto 4.952](https://finanzasdigital.com/gaceta-oficial-42880-decreto-4952/) · [ley.com.ve LOTTT 142](https://www.ley.com.ve/laboral/lottt-articulo-142-garantia-y-calculo-de-prestaciones-sociales) · [naymaconsultores.com prestaciones](https://naymaconsultores.com/claves-prestaciones-sociales-venezuela/) · [naymaconsultores.com cestaticket $40](https://naymaconsultores.com/tsj-ordena-pago-de-cestaticket-socialista-indexado-a-40-dolares/) · [finiquitojusto.com horas extra](https://finiquitojusto.com/derechos-laborales/horas-extra-venezuela/) · [TSJ-SCS sent. 523/2025](https://historico.tsj.gob.ve/decisiones/scs/noviembre/349820-523-131125-2025-24-058.HTML) · [accesoalajusticia.org inamovilidad](https://accesoalajusticia.org/inamovilidad-laboral-por-dos-2-anos-2025-2026-para-trabajadorases-de-los-sectores-publico-y-privado/) · [2001online factura IVSS abril 2026](https://2001online.com/servicios/ivss-habilita-factura-de-abril-2026-patronos-deben-cumplir-pagos-para-evitar-sanciones-legales-20265215140)

### Nota de diseño Odoo (crítica)
- **Tres bases salariales distintas** por empleado/nómina: (a) **salario normal** → IVSS, RPE, INCES 2%, ISLR, vacaciones, bono vacacional; (b) **salario integral** → FAOV, prestaciones; (c) **total pagos (salarial + no salarial)** → CEPP 9% con piso USD 240 BCV.
- La deducción SSO/RPE **NO es un % plano mensual**: implementar la **cuenta de lunes del período** (4 o 5) o replicar la factura TIUNA.
- Modelar tasas/topes como `hr.rule.parameter` + `hr.rule.parameter.value` **versionados por fecha** (patrón de las localizaciones oficiales tipo `l10n_be_hr_payroll`), nunca hardcodeados.
- Salario pactado en USD (práctica dominante): campo "salario USD" en contrato como moneda de cuenta + conversión a Bs a tasa BCV de la fecha de pago (art. 128 Ley BCV; SCS 084/2022, 134/2025). Provisiones de prestaciones/utilidades llevadas en USD y convertidas al pagar.
- Log de auditoría: bonos "no salariales" regulares tienen riesgo de recalificación salarial (art. 104 LOTTT) — documentar la política por compañía.

---

## 2. PARÁMETROS VOLÁTILES (parametrizar como `hr.rule.parameter` versionado por fecha)

| Parámetro | Último valor conocido (jul-2026) | Fuente oficial / instrumento | Frecuencia de cambio | Estrategia de actualización |
|-----------|----------------------------------|------------------------------|----------------------|------------------------------|
| **Salario mínimo nacional** | **Bs. 130,00**/mes (sin cambio desde 15-03-2022) | Decreto 4.653, G.O. 6.691 Ext. — próximo cambio solo por decreto presidencial en Gaceta | Congelado 4+ años; monitorear cada 1° de mayo y anuncios ejecutivos | Manual, con alerta automatizada sobre Gaceta/prensa confiable. ⚠️ Mueve topes SSO (5 SM) y RPE (10 SM) |
| **Tope SSO** (derivado) | Bs. 650,00 (5 × SM) | RGLSS art. 98 | Cuando cambie el SM | Calculado, no almacenado |
| **Tope RPE** (derivado) | Bs. 1.300,00 (10 × SM) | LRPE art. 46 / LOSSS art. 116 | Cuando cambie el SM | Calculado |
| **Cestaticket** | **USD 40/mes** × tasa BCV día de pago (Gaceta solo dice Bs 1.000 de 2023; criterio: SCS 712/2024 + anuncio 30-04-2026) | Anuncios ejecutivos + jurisprudencia; [naymaconsultores.com](https://naymaconsultores.com/tsj-ordena-pago-de-cestaticket-socialista-indexado-a-40-dolares/) | Ajustes por anuncio presidencial (típico 1-may / 1-oct) | Parametrizar el monto en USD |
| **Ingreso Mínimo Integral Indexado (IMI)** — piso base CEPP | **USD 240/mes** (40 cestaticket + 200 bono guerra) desde may-2026; histórico: 130 (2024) → 160 (2025) → 240 (2026) | Anuncio Ejecutivo 30-04-2026, SIN Gaceta; [naymaconsultores.com IMI](https://naymaconsultores.com/ingreso-minimo-integral-indexado-a-doscientos-cuarenta-dolares/) | Patrón: cada 1° de mayo | Parámetro USD; afecta SOLO piso CEPP, NO topes IVSS/RPE |
| **Unidad Tributaria (UT)** | **Bs. 43,00** desde 02-06-2025 | Providencia SNAT/2025/000048, G.O. 43.140; [accesoalajusticia.org](https://accesoalajusticia.org/reajustado-el-valor-de-la-unidad-tributaria-u-t-a-bs-4300/) | Irregular (may-2023, jun-2025); teóricamente anual | Tabla con historial de vigencias. Uso restringido a tributos SENIAT (umbral ISLR 1.000 UT, desgravamen 774 UT, rebajas 10 UT, sustraendo 83,3334×UT×%) |
| **Tasa BCV USD/VES** | 737,88 Bs/USD (23-jul-2026, verificado en vivo) | BCV: [bcv.org.ve/estadisticas/tipo-de-cambio-de-referencia](https://www.bcv.org.ve/estadisticas/tipo-de-cambio-de-referencia) (sin API oficial) | **Diaria** (días hábiles bancarios) | **Automatizar**: primaria [ve.dolarapi.com/v1/dolares/oficial](https://ve.dolarapi.com/v1/dolares/oficial) (gratis, sin key); fallback scraping BCV o pydolarve.org. Escribir `res.currency.rate` vía cron o proceso externo (XML-RPC) |
| **Tasa de cambio moneda de mayor valor (~EUR)** | Publicada por BCV | BCV | Diaria | Necesaria para: multas COT/CEPP (1.000×), umbral LOCTI (150.000×) |
| **Tasa interés prestaciones sociales (promedio activa/pasiva)** | Últimos puntuales: ene-2025 activa 59,12% / promedio 47,56%; último aviso: BCV N° 5.503 (G.O. 43.322, 24-02-2026) | [bcv.org.ve > Tasa de interés prestaciones sociales](https://www.bcv.org.ve/estadisticas/tasa-de-interes-prestaciones-sociales) | **Mensual** | Captura mensual (scraping/manual) antes de cada corrida de intereses. Caso típico (contabilidad): tasa PROMEDIO; mora/sin depósito: ACTIVA |
| **Base mínima INCES por trabajador** | ≈ **10 EUR/mes** a tasa BCV (regla operativa del portal SIGAT, sin providencia localizada; una fuente la cita como $10) | Reportado por [Gálac nov-2025](https://galac.com/galac-blog/aporte-inces-2-porciento-nuevo-portal/) y [LSTributos](https://www.lstributos.com/2025/10/declaracion-trimestral-del-inces-en.html) | Desconocida (criterio del portal) | Parámetro con bandera "sin Gaceta — confirmar" |
| **% de retención ISLR por empleado** | Individual, del AR-I | Decreto 1.808 arts. 4-7 | Ene + revisiones mar/jun/sep/dic | Campo por empleado con vigencias |
| **Días de utilidades y bono vacacional por compañía** | 30-120 / 15-30 según convención o política | LOTTT 131-132, 192 | Por convención colectiva | Parámetro por compañía |

---

## 3. PARAFISCALES NO-NÓMINA — **modelar en CONTABILIDAD, nunca en el motor de nómina**

Son % de ingresos o utilidad, no de salarios. Recomendación Odoo: asientos recurrentes / provisiones al cierre + actividades de vencimiento. La nómina solo aporta un dato: el **headcount** (umbral FONA).

| Aporte | Tasa | Base | Umbral de entrada | Periodicidad y plazo | Portal | Fundamento | Notas |
|--------|------|------|-------------------|----------------------|--------|------------|-------|
| **LOCTI (FONACIT)** | 0,5% general · 1% hidrocarburos/minería · 2% alcohol/tabaco/casinos | **Ingresos brutos MENSUALES** (amplia: incluye diferencial cambiario, intereses) | Ingresos brutos anuales > **150.000 × tipo cambio moneda mayor valor BCV** (ya no UT) | **Mensual** desde reforma 2022 — declarar/pagar en 15 días del cierre del mes | [SIDCAI](https://sidcai.fonacit.gob.ve/) | Reforma LOCTI G.O. 6.693 Ext. 01-04-2022; Prov. FONACIT 015-004-2024 | Multa de pleno derecho: 50% del aporte del mes. Posible reforma 2026 NO confirmada en Gaceta |
| **Fondo Nacional del Deporte** | 1% | **Utilidad neta/ganancia contable anual** | Utilidad > 20.000 UT (= Bs. 860.000 con UT 43) | Anual — 120 días continuos tras cierre; fraccionable en 3 porciones | Portal FND/IND en línea | Ley Org. Deporte art. 68 (G.O. 39.741, 23-08-2011); Regl. Parcial N°1 2012 | Hasta 50% ejecutable en proyectos deportivos propios aprobados. Declarativa aunque no supere umbral |
| **FONA (antidrogas)** | 1% (50+ trabajadores) · 2% alcohol/tabaco | **Utilidad neta contable antes de ISLR** (VEN-NIF) | Haber tenido **50+ trabajadores** en cualquier momento del ejercicio | Anual — 60 días continuos tras cierre (cierre 31-12-2025 → 02-03-2026) | [SIGAT-FONA](https://www.fona.gob.ve/) (fona.sigat.net, desde 02-08-2025, exige re-registro) | Ley Orgánica de Drogas arts. 32 y 34 (G.O. 39.546, 05-11-2010) | Multa: doble del aporte (triple en reincidencia). Con pérdida: declarar en cero. **El módulo de nómina debe exponer headcount máximo del ejercicio** |
| **INATUR (turismo)** | 1% ingresos brutos | Solo prestadores turísticos | Sectorial | Mensual (15 días) | MINTUR/INATUR | Ley Org. de Turismo | Solo si el cliente es del sector |
| **Telecom (CONATEL)** | 0,5% + 1% FSU + 0,5% FIDETEL + 4% resp. social radio/TV | Ingresos brutos | Sectorial | Según ley sectorial | CONATEL | LOTEL | Solo operadores |
| **Timbre fiscal 1×1000 (estadal)** | 1‰ | Órdenes de pago de ENTES PÚBLICOS ≥ 50 UT a contratistas | — | Por operación | Retiene el ente público | Leyes estadales + ley nacional supletoria | **NO toca nómina.** Solo relevante como retención sufrida en CxC con clientes del Estado |
| **Contribución cultural** | — | — | — | — | — | D-L 1.391 Ley Org. Cultura (2014) | **Dormida**: sin reglamento ni recaudación conocida a 2026. No modelar |
| **INAMUJER** | — | — | — | — | — | — | **No existe** (verificado). No modelar |

**Fuentes:** [PwC Tax Summaries Venezuela (rev. 12-01-2026)](https://taxsummaries.pwc.com/venezuela/corporate/other-taxes) · [rodriguezc.com FND](https://rodriguezc.com/14-claves-aporte-fondo-nacional-deporte/) · [rodriguezc.com FONA](https://rodriguezc.com/10-claves-saber-si-soy-aportante-ley-drogas-fona/) · [Grant Thornton LOCTI mensual](https://www.grantthornton.com.ve/globalassets/1.-member-firms/venezuela/2024/notas-informativas-2024/declaracion-mensual-de-los-aportes-para-la-ciencia-tecnologia-innovacion-y-sus-aplicaciones.pdf) · [Moore FONA-SIGAT](https://www.moore-venezuela.com/en/registro-en-el-portal-sigat-la-nueva-plataforma-del-fona/) · [badellgrau.com LOCTI](https://badellgrau.com/procedimiento-correspondiente-a-la-liquidacion-autoliquidacion-pago-y-declaracion-mensual-de-los-aportes-a-la-ciencia-tecnologia-innovacion-y-sus-aplicaciones/)

---

## 4. REPORTES LEGALES QUE LA NÓMINA DEBE GENERAR

| # | Reporte | Contenido mínimo | Frecuencia / plazo | Destinatario |
|---|---------|------------------|--------------------|--------------|
| 1 | **Recibo de pago (art. 106 LOTTT)** | Detalle de asignaciones y deducciones, salario en Bs (con contravalor si se pactó USD — los recibos solo en Bs son indicio de moneda de pago Bs) | Cada pago | Trabajador |
| 2 | **AR-C (comprobante anual de retenciones ISLR)** | RIF patrono/trabajador, total pagado sueldos, total ISLR retenido | Antes del **31 de enero** y al cese | Trabajador (Decreto 1.808 art. 24) |
| 3 | **AR-I (registro y aplicación)** | % vigente por empleado, historial de variaciones (mar/jun/sep/dic); cálculo sustituto del patrono si no lo entrega (art. 6) | Anual + trimestral | Interno / soporte SENIAT |
| 4 | **Relación anual informativa de retenciones ISLR** | Declaración electrónica de retenciones practicadas | Anual + entero mensual | SENIAT |
| 5 | **Soporte factura TIUNA / novedades IVSS** | Nómina activa con salarios normales, ingresos/egresos, cambios salariales (cargar en ≤5 días hábiles); conciliación factura vs. nómina activa; semanas/lunes cotizados | Mensual | IVSS-TIUNA |
| 6 | **Planilla FAOV** | Nómina con salario integral, 3% por trabajador (2%+1%) | Mensual (pagar antes de que la planilla se anule a los 5 días hábiles) | BANAVIH — FAOV en Línea |
| 7 | **Declaración trimestral INCES 2%** | Nómina mensual de salario normal por cada mes del trimestre (plantilla oficial + constancias IVSS); en cero si <5 trabajadores | Trimestral (primeros 5 días hábiles abr/jul/oct/ene) | INCES-SIGAT |
| 8 | **Declaración INCES ½% utilidades** | Total utilidades pagadas, fecha de pago, nº trabajadores, resumen PDF | Dentro de 10 días del pago de utilidades | INCES-SIGAT |
| 9 | **Forma 19 DPP (CEPP 9%)** | Total pagos por trabajador (salarial + no salarial), aplicación de piso USD 240 BCV | Mensual, calendario por terminal RIF | SENIAT |
| 10 | **Informe trimestral de trabajadores activos (CEPP)** | Headcount activo en nómina | Trimestral | SENIAT (Prov. SNAT/2024/000042) |
| 11 | **Declaración trimestral RNET/MINTRA** | Nómina completa (cédula, cargo, salario), altas/bajas con fechas, horas trabajadas, condiciones (sindicato, vacaciones, HE, bonos), solvencias IVSS/FAOV/INCES | Trimestral (15 días hábiles tras cierre); en cero si no hay trabajadores | MPPPST (RNET, base de la Solvencia Laboral) |
| 12 | **Libro/registro de horas extraordinarias (art. 183 LOTTT)** | HE por trabajador con acumulados; warning >100 h/año y >10 h/semana; soporte de autorización de Inspectoría | Permanente | Inspectoría del Trabajo |
| 13 | **Registro de horario de trabajo** | Horarios sellados ante la Inspectoría | Una vez + cambios | Inspectoría |
| 14 | **Estado de cuenta de prestaciones por trabajador** | Garantía trimestral, días adicionales, intereses (tasa del mes), anticipos (tope 75%), comparativo art. 142.c-d para liquidación | Trimestral/anual + al término (pago en 5 días) | Trabajador / auditoría |
| 15 | **Indicador headcount máximo del ejercicio** | ¿Alcanzó 50 trabajadores en algún momento? (umbral FONA) y 5+ (umbral INCES) | Anual | Interno/contabilidad |
| 16 | **Liquidación final** | MAX(garantía+intereses, retroactivo 30 días/año), vacaciones y bono fraccionados, utilidades fraccionadas, retenciones judiciales pendientes | Al término | Trabajador |

**Fuentes:** [consultasvenezuela.com RNET](https://consultasvenezuela.com/minpptrass-mintra/) · [mistramitesyrequisitos.com declaración trimestral](https://mistramitesyrequisitos.com/venezuela/certificado-de-declaracion-trimestral-condiciones-laborales-de-trabajo/) · [gerenciaytributos AR-C](https://gerenciaytributos.blogspot.com/2020/01/que-es-el-arc-islr.html) · [galac.com AR-C](https://galac.com/galac-blog/emite-a-tiempo-el-comprobante-arc/) · [lablabor.com.ve TIUNA 5 días](https://www.lablabor.com.ve/patronos-deben-actualizar-salarios-en-sistema-tiuna-del-ivss-en-un-lapso-de-5-dias/) · [solvencia.ivss.gob.ve](https://solvencia.ivss.gob.ve/)

---


## 5. PREGUNTAS ABIERTAS / ZONAS GRISES — requieren decisión del usuario o monitoreo

### Decisiones de negocio (bloquean la configuración)
1. **Clase de riesgo IVSS de cada compañía cliente** (9/10/11%): la fija el IVSS al inscribir (Forma 14-01). Parametrizar por compañía — nunca asumir 9%.
2. **Días de utilidades (30-120) y bono vacacional (15-30) por compañía** según convención colectiva o política.
3. **¿La empresa pagará "bono de guerra"/bonos en divisas al personal privado?** No es obligación legal publicada (solo exhorto). Definir política y tratamiento: no salarial (riesgo de recalificación art. 104 LOTTT; sentencias SCS 134/2025 y 523/2025 favorecen la exclusión pero son fact-specific y la carga probatoria es del patrono) vs. salarial (cotiza y genera pasivo de prestaciones). En cualquier caso **SÍ entra en base CEPP**.
   → **Criterio de implementación** conforme a la SCS 523 del 13-11-2025 (Bencomo vs. INDULAC): `VE_CESTA_COMP` (complemento de cestaticket, art. 105.2 — sin ISLR, solo base CEPP, contable como la cesta), `VE_BONO_NS` (bono con fin social genérico — conserva ISLR como dirección conservadora: la 523 es doctrina laboral, no tributaria) y `VE_LIQ_COMP` (compensación en el finiquito de anticipos/bonificación especial pagados al cese, criterio reiterado por la 523). El fin social del bono debe documentarse en el expediente del trabajador.
4. **¿Dónde se deposita la garantía de prestaciones?** (fideicomiso / Fondo Nacional / contabilidad) — determina la tasa de interés aplicable (rendimiento / rendimiento / promedio BCV) y el asiento.
5. **Convención especial escrita para salario en divisas**: si el salario está pactado en USD, documentar moneda de cuenta vs. moneda de pago (los recibos solo en Bs son indicio de pago en Bs).
6. **Retenciones judiciales de manutención**: % o monto según cada oficio judicial — parametrizar por empleado.

### Zonas grises legales (documentar el criterio adoptado)
7. **Prestaciones/liquidaciones en la base CEPP**: la ley no las excluye expresamente; el criterio profesional prevaleciente las excluye (no son "salario ni bonificación"). Riesgo en fiscalización — documentar.
8. **Base mínima INCES de 10 EUR/trabajador**: regla operativa del portal SIGAT sin providencia en Gaceta localizada (una fuente dice $10). Confirmar antes de parametrizar.
9. **Multas IVSS en UT**: el COT restringe la UT (Bs 43) a tributos SENIAT; cómo liquida el IVSS sus multas en la práctica es zona gris.
10. **Artículos exactos del RGLSS** para plazo de pago (5 días hábiles) y tasas por riesgo (art. 109 vs. 192) — cotejar en Gaceta para documentación formal.
11. **Plazo del ½% INCES** ("10 días tras el pago"): confirmado en fuentes consistentes y **art. 50** del Decreto-Ley 2014, pero conviene cotejar el texto de Gaceta para el vencimiento en el ERP.
12. **Base amplia ISLR (art. 31 LISLR reformado) vs. salario normal (SC 301/2007)**: la práctica retiene sobre salario normal; el SENIAT ha pretendido base amplia en fiscalizaciones — riesgo a documentar.

### Monitoreo permanente (candidatos a alertas automatizadas)
13. **Salario mínimo Bs. 130**: cualquier decreto nuevo mueve topes SSO/RPE. (Ojo: circulan fakes — un "aumento a $800-1.000" fue desmentido como video IA en jun-2026.)
14. **IMI/piso CEPP**: patrón de ajuste cada 1° de mayo (130→160→240 USD); aún sin Gaceta. Igual el cestaticket USD 40.
15. **UT Bs 43**: posible providencia SENIAT 2S-2026 (patrón irregular: 2023, 2025).
16. **Tasa de interés de prestaciones BCV**: capturar mensualmente antes de cada corrida.
17. **Numeración de la providencia del calendario CEPP 2026**: mayoría cita SNAT/2025/000093 (G.O. 43.273, 09-12-2025); LEĜA cita 000092 — cotejar Gaceta.
18. **Exoneración CEPP para emprendimientos RNE**: vencía may-2025; sin decreto de prórroga localizado.
19. **Posible reforma LOCTI 2026** (agenda legislativa, no confirmada en Gaceta) y criterio FONA sobre si el 2% alcohol/tabaco sustituye o se acumula con el 1%.
20. **Ecosistema Odoo**: madurez del port OCA/payroll 19.0; si MI ERP APP ofrece l10n_ve_payroll para 17/18 y si incluye ISLR (AR-I/AR-C); si Binaural libera nómina en su roadmap 19; alcance/precio de "RRHH VE" de 3MIT; verificación manual de endpoints pydolarve.org.
21. **Campos exactos del formulario trimestral RNET vigente**: validar contra una declaración real antes de diseñar el reporte (el portal MINTRA cambia sin aviso).