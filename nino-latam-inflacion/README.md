# El Niño e inflación en América Latina

**Pregunta:** ¿Sube la inflación en los años de El Niño fuerte, y más en los países que exportan alimentos?

*Bryan Román · Economista — análisis reproducible, 23-12-2026. Todos los números salen del código de este repositorio con datos públicos; nada se escribió a mano.*

![Gráfico](grafico.png)

## Hallazgos

- El índice ONI de NOAA (anomalía de temperatura del Pacífico, la medida oficial de El Niño) marcó 2,73 °C en SON 2026; solo 0 estaciones trimestrales desde 1950 lo igualan o superan.
- En el promedio de 15 países de América Latina (1995-2024, sin 2020) NO hay un efecto regional claro de El Niño sobre el inflación: -0,68 pp por +1 °C (año del evento + siguiente), prueba de permutación p=0,617. El promedio esconde países que se mueven en sentidos opuestos.
- Separando por tipo de comercio, los países con más peso de alimentos en sus exportaciones difieren en -2,15 pp por +1 °C respecto de los demás (p=0,150, no significativo).
- País por país: 2 de 15 muestran un efecto distinto de cero al 10%. Mayor efecto negativo: Ecuador (-15,78 pp por +1 °C; p=0,194); mayor positivo: Uruguay (2,20 pp; p=0,233).
- Ecuador: -15,78 pp de inflación por cada +1 °C de ONI (IC 95%: -39,58 a 8,01; p=0,194; 29 años), no distinguible de cero con datos anuales.

## Método

Variable climática: media anual del ONI de NOAA CPC y su rezago de un año (el efecto se mide como la suma: año del evento + año siguiente); robustez con el máximo anual. Resultado: Inflation, consumer prices (annual %) (FP.CPI.TOTL.ZG). Por país: MCO con crecimiento mundial como control y errores HAC (Newey-West, 2 rezagos). Panel: efectos fijos de país e interacción con el grupo de países con peso alto de alimentos en sus exportaciones (TX.VAL.FOOD.ZS.UN, promedio de los últimos 15 años, corte en la mediana), errores agrupados por año. Prueba de permutación (999 barajas de la secuencia anual del ONI). Robustez: dejar un país fuera.

## Comprobaciones automáticas

| Comprobación | Tipo | Resultado | Detalle |
|---|---|---|---|
| reproducción numpy = statsmodels (por país) | integridad | ✅ | máx. diferencia 2.84e-14 |
| cobertura: ≥ 12 países con ≥ 25 años | integridad | ✅ | 15 países, n mediano 29 |
| definición alternativa (ONI máximo del año): mismo signo por país | robustez | ✅ | 87% de los países conservan el signo |
| dejar un país fuera: el efecto regional conserva el signo | robustez | ✅ | rango -0,92 a -0,44 |
| prueba de permutación del efecto regional (999) | robustez | ⚠️ no pasa | p=0,617 |

Las comprobaciones de *integridad* deben pasar para publicar. Las de *robustez* no bloquean: deciden cómo se redacta el resultado (robusto vs. no concluyente).

Estado: **integridad verificada**.

## Limitaciones

- Asociación, no causalidad: otros choques del mismo año (precios de materias primas) pueden coincidir con El Niño.
- Datos anuales: el efecto dentro del año (temporada de lluvias) se diluye.
- La segmentación por tipo de comercio usa la participación de alimentos en las exportaciones de mercancías.

## Literatura relacionada

Referencias encontradas en Crossref por tema (metadatos reales con DOI; listadas como contexto, no como respaldo de los resultados de arriba).

- Anderl, Caporale (2025). *Global food prices and inflation*. British Food Journal. https://doi.org/10.1108/bfj-05-2024-0428
- Soskic (2015). *Inflation impact of food prices: Case of Serbia*. Ekonomika poljoprivrede. https://doi.org/10.5937/ekopolj1501041s
- EL GHIN, EL-KARIMI (2020). *Global Food Commodity Prices and Domestic Food Inflation: Some Insights from Morocco*. New Medit. https://doi.org/10.30682/nm2003d
-  (2026). *FUEL PRICES AND FOOD INFLATION IN ECUADOR: EMPIRICAL EVIDENCE FROM 2018–2025*. Acta Innovations. https://doi.org/10.62441/actainnovations.v63i1s.1532
- Mujahid Zaman, Rana Ejaz Ali Khan (2020). *Do Food Prices Affect Non-Food Prices? A New Dimension of Inflation Transmission in Pakistan*. RADS Journal of Business Management. https://doi.org/10.37962/jbm.v1i2.11

## Datos y procedencia

| Archivo | Fuente | Descargado | SHA-256 |
|---|---|---|---|
| `data/noaa_oni.txt` | https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt | 2026-12-23T10:00:04 | `437ecb9a1775e895…` |
| `data/wb_FP.CPI.TOTL.ZG.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/F | 2026-12-23T10:00:05 | `55a96b93df217078…` |
| `data/wb_TX.VAL.FOOD.ZS.UN.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/T | 2026-12-23T10:00:06 | `6b2325ddb452a2d0…` |
| `data/wb_NY.GDP.MKTP.KD.ZG.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/N | 2026-12-23T10:00:07 | `bfa289dd94cefc98…` |

Para repetirlo: `pip install -r requirements.txt && python codigo/correr.py nino-latam-inflacion`

¿Necesitas un análisis o un reporte así para tu negocio? [Reportes, flujo de caja y plantillas para pymes](https://bryan-roman-ai.github.io/servicios/)
