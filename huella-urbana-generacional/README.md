# Huella de carbono, urbanización y consumo en América Latina (modelo STIRPAT)

**Pregunta:** ¿Qué pesa más en las emisiones per cápita de la región, la urbanización, el consumo de los hogares o la estructura generacional?

*Bryan Román · Economista — análisis reproducible, 02-12-2026. Todos los números salen del código de este repositorio con datos públicos; nada se escribió a mano.*

![Gráfico](grafico.png)

## Hallazgos

- Panel de 17 países (1995-2023, 464 observaciones) con efectos fijos de país y de año: un aumento de 1% en consumo de los hogares per cápita se asocia con 0,53% en emisiones de CO2 per cápita (IC 95%: 0,31 a 0,75; p<0,001; signo estable al quitar países).
- 1 punto más de población urbana (% del total) se asocia con 0,13% en emisiones de CO2 per cápita (IC 95%: -1,16 a 1,42; p=0,843; signo inestable al quitar países).
- 1 punto más de población en edad de trabajar (15-64, %) se asocia con 0,09% en emisiones de CO2 per cápita (IC 95%: -2,00 a 2,17; p=0,936; signo inestable al quitar países).

## Método

Variable dependiente: Carbon dioxide (CO2) emissions excluding LULUCF per capita (t CO2e/capita) (EN.GHG.CO2.PC.CE.AR5, log). Explicativas: Households and NPISHs Final consumption expenditure per capita (constant 2015 US$) (NE.CON.PRVT.PC.KD, log); Urban population (% of total population) (SP.URB.TOTL.IN.ZS); Population ages 15-64 (% of total population) (SP.POP.1564.TO.ZS). MCO con efectos fijos de país y de año (LSDV), errores agrupados por país. Checks: estimador within, dejar un país fuera, subperiodos, VIF.

## Comprobaciones automáticas

| Comprobación | Tipo | Resultado | Detalle |
|---|---|---|---|
| reproducción numpy = statsmodels (LSDV) | integridad | ✅ | consumo de los hogares per cápita: LSDV 0,531 vs within 0,526; población urbana (% del total): LSDV 0,001 vs within 0,001; población en edad de trabajar (15-64, %): LSDV 0,001 vs within 0,001 |
| cobertura ≥ 10 países y ≥ 150 observaciones | integridad | ✅ | 17 países, 464 obs. |
| dejar un país fuera: signos estables | robustez | ⚠️ no pasa | consumo de los hogares per cápita: estable; población urbana (% del total): CAMBIA de signo; población en edad de trabajar (15-64, %): CAMBIA de signo |
| estabilidad por subperiodos (informativo) | robustez | ✅ | consumo de los hogares per cápita: 0,545 → 0,669; población urbana (% del total): 0,008 → 0,004; población en edad de trabajar (15-64, %): -0,020 → 0,017 |
| multicolinealidad (VIF < 10) | robustez | ✅ | consumo de los hogares per cápita 1,1; población urbana (% del total) 1,2; población en edad de trabajar (15-64, %) 1,2 |

Las comprobaciones de *integridad* deben pasar para publicar. Las de *robustez* no bloquean: deciden cómo se redacta el resultado (robusto vs. no concluyente).

Estado: **integridad verificada**.

## Limitaciones

- La huella ecológica completa (Global Footprint Network) requiere licencia; aquí se usa CO2 per cápita como huella de carbono.
- Asociación condicional, no causalidad.
- Indicadores del Banco Mundial con revisiones periódicas.

## Literatura relacionada

Referencias encontradas en Crossref por tema (metadatos reales con DOI; listadas como contexto, no como respaldo de los resultados de arriba).

- Shahbaz, Loganathan, Muzaffar (2016). *How urbanization affects CO 2 emissions in Malaysia? The application of STIRPAT model*. Renewable and Sustainable Energy Reviews. https://doi.org/10.1016/j.rser.2015.12.096
- Xu, Huang, Yue (2020). *Reexamining the relationship between urbanization and pollutant emissions in China based on the STIRPAT model*. Journal of Environmental Management. https://doi.org/10.1016/j.jenvman.2020.111134
- Nosheen, Abbasi, Iqbal (2020). *Analyzing extended STIRPAT model of urbanization and CO2 emissions in Asian countries*. Environmental Science and Pollution Research. https://doi.org/10.1007/s11356-020-10276-3
- Liu, Han (2021). *Impacts of Urbanization and Technology on Carbon Dioxide Emissions of Yangtze River Economic Belt at Two Stages: Based on an Extended STIRPAT Model*. Sustainability. https://doi.org/10.3390/su13137022
- Valencia-Herrera, Santillán-Salgado, Venegas-Martínez (2020). *On the Interaction among Economic Growth, Energy-Electricity Consumption, CO2 Emissions, and Urbanization in Latin America*. Revista Mexicana de Economía y Finanzas. https://doi.org/10.21919/remef.v15i4.553

## Datos y procedencia

| Archivo | Fuente | Descargado | SHA-256 |
|---|---|---|---|
| `data/wb_EN.GHG.CO2.PC.CE.AR5.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY/indicator/EN.GH | 2026-12-02T10:00:53 | `6c6e8595736fe98a…` |
| `data/wb_NE.CON.PRVT.PC.KD.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY/indicator/NE.CO | 2026-12-02T10:01:09 | `f99a9dfb6a8fdf0c…` |
| `data/wb_SP.URB.TOTL.IN.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY/indicator/SP.UR | 2026-12-02T10:01:30 | `13e7cefff91b3166…` |
| `data/wb_SP.POP.1564.TO.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY/indicator/SP.PO | 2026-12-02T10:02:07 | `3a4e58435c648f2f…` |

Para repetirlo: `pip install -r requirements.txt && python codigo/correr.py huella-urbana-generacional`

¿Quieres aplicar análisis reproducible, automatización o formación en IA en tu empresa? [Consultoría y formación en IA, datos y automatización](https://bryan-roman-ai.github.io/servicios/)
