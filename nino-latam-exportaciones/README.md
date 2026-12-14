# El Niño y las exportaciones, segmentado por país exportador de alimentos o de combustibles

**Pregunta:** ¿Los países que dependen de combustibles reaccionan distinto a El Niño que los exportadores de alimentos?

*Bryan Román · Economista — análisis reproducible, 09-12-2026. Todos los números salen del código de este repositorio con datos públicos; nada se escribió a mano.*

![Gráfico](grafico.png)

## Hallazgos

- El índice ONI de NOAA (anomalía de temperatura del Pacífico, la medida oficial de El Niño) marcó 2,73 °C en SON 2026; solo 0 estaciones trimestrales desde 1950 lo igualan o superan.
- En el promedio de 17 países de América Latina (1981-2024, sin 2020) NO hay un efecto regional claro de El Niño sobre el crecimiento de las exportaciones: -0,21 pp por +1 °C (año del evento + siguiente), prueba de permutación p=0,892. El promedio esconde países que se mueven en sentidos opuestos.
- Separando por tipo de comercio, los países con más peso de combustibles en sus exportaciones difieren en 1,02 pp por +1 °C respecto de los demás (p=0,289, no significativo).
- País por país: 4 de 17 muestran un efecto distinto de cero al 10%. Mayor efecto negativo: Panamá (-9,95 pp por +1 °C; p=0,003); mayor positivo: Brasil (8,67 pp; p=0,054).
- Ecuador: -0,17 pp de crecimiento de las exportaciones por cada +1 °C de ONI (IC 95%: -5,30 a 4,95; p=0,947; 43 años), no distinguible de cero con datos anuales.

## Método

Variable climática: media anual del ONI de NOAA CPC y su rezago de un año (el efecto se mide como la suma: año del evento + año siguiente); robustez con el máximo anual. Resultado: Exports of goods and services (annual % growth) (NE.EXP.GNFS.KD.ZG). Por país: MCO con crecimiento mundial como control y errores HAC (Newey-West, 2 rezagos). Panel: efectos fijos de país e interacción con el grupo de países con peso alto de combustibles en sus exportaciones (TX.VAL.FUEL.ZS.UN, promedio de los últimos 15 años, corte en la mediana), errores agrupados por año. Prueba de permutación (999 barajas de la secuencia anual del ONI). Robustez: dejar un país fuera.

## Comprobaciones automáticas

| Comprobación | Tipo | Resultado | Detalle |
|---|---|---|---|
| reproducción numpy = statsmodels (por país) | integridad | ✅ | máx. diferencia 7.11e-15 |
| cobertura: ≥ 12 países con ≥ 25 años | integridad | ✅ | 17 países, n mediano 43 |
| definición alternativa (ONI máximo del año): mismo signo por país | robustez | ✅ | 82% de los países conservan el signo |
| dejar un país fuera: el efecto regional conserva el signo | robustez | ⚠️ no pasa | rango -0,78 a 0,72 |
| prueba de permutación del efecto regional (999) | robustez | ⚠️ no pasa | p=0,892 |

Las comprobaciones de *integridad* deben pasar para publicar. Las de *robustez* no bloquean: deciden cómo se redacta el resultado (robusto vs. no concluyente).

Estado: **integridad verificada**.

## Limitaciones

- Asociación, no causalidad: otros choques del mismo año (precios de materias primas) pueden coincidir con El Niño.
- Datos anuales: el efecto dentro del año (temporada de lluvias) se diluye.
- La segmentación por tipo de comercio usa la participación de combustibles en las exportaciones de mercancías.

## Literatura relacionada

Referencias encontradas en Crossref por tema (metadatos reales con DOI; listadas como contexto, no como respaldo de los resultados de arriba).

- Asche, Cojocaru, Gaasland (2018). *Cod stories: Trade dynamics and duration for Norwegian cod exports*. Journal of Commodity Markets. https://doi.org/10.1016/j.jcomm.2017.12.002
- Fuje (2020). *Transportation Cost, Fuel Subsidies, and Commodity Prices*. World Trade Review. https://doi.org/10.1017/s1474745620000336
- El-Karimi, El-Ghini (2020). *The Transmission of Global Commodity Prices to Consumer Prices in a Commodity Import-Dependent Country: Evidence from Morocco*. Scientific Annals of Economics and Business. https://doi.org/10.47743/saeb-2020-0008
- Fisabilillah (2023). *Quality Trends in Cocoa Commodity Exports and Prices from Indonesia Plantations*. Gorontalo Development Review. https://doi.org/10.32662/golder.v0i0.2651
- Judijanto (2025). *Centralizing Commodity Exports: State Trading, Competitiveness, and Governance Trade-Offs Indonesia’s Palm Oil and Coal Sectors*. Letters in Economic Research Updates. https://doi.org/10.66311/3068-9236.02.02.04

## Datos y procedencia

| Archivo | Fuente | Descargado | SHA-256 |
|---|---|---|---|
| `data/noaa_oni.txt` | https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt | 2026-12-09T17:55:40 | `437ecb9a1775e895…` |
| `data/wb_NE.EXP.GNFS.KD.ZG.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/N | 2026-12-09T17:56:30 | `43acfef0dd9f9d0c…` |
| `data/wb_TX.VAL.FUEL.ZS.UN.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/T | 2026-12-09T17:56:33 | `dcc878da9376b425…` |
| `data/wb_NY.GDP.MKTP.KD.ZG.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;WLD/indicator/N | 2026-12-09T17:56:33 | `1ec221bae6e966fc…` |

Para repetirlo: `pip install -r requirements.txt && python codigo/correr.py nino-latam-exportaciones`

¿Quieres aplicar análisis reproducible, automatización o formación en IA en tu empresa? [Consultoría y formación en IA, datos y automatización](https://bryan-roman-ai.github.io/servicios/)
