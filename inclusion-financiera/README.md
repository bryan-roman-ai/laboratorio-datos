# Inclusión financiera, Ecuador frente a la región

**Pregunta:** ¿Cuántos adultos tienen cuenta, ahorran o piden prestado formalmente en Ecuador vs LATAM?

*Bryan Román · Economista — análisis reproducible, 30-12-2026. Todos los números salen del código de este repositorio con datos públicos; nada se escribió a mano.*

![Gráfico](grafico.png)

## Hallazgos

- adultos con cuenta financiera (%): Ecuador 64,51 en 2024 (puesto 9 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 60,92); en 2011 era 36,74.
- adultos del 40% más pobre con cuenta (%): Ecuador 56,45 en 2024 (puesto 8 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 45,56); en 2011 era 22,75.
- sucursales bancarias por 100.000 adultos: Ecuador 8,04 en 2024 (puesto 18 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 11,82); en 2011 era 12,64.

## Método

Último dato disponible por país y primer dato del periodo; ranking descendente.

## Comprobaciones automáticas

| Comprobación | Tipo | Resultado | Detalle |
|---|---|---|---|
| cobertura FX.OWN.TOTL.ZS | integridad | ✅ | 19 países |
| cobertura FX.OWN.TOTL.40.ZS | integridad | ✅ | 19 países |
| cobertura FB.CBK.BRCH.P5 | integridad | ✅ | 19 países |

Las comprobaciones de *integridad* deben pasar para publicar. Las de *robustez* no bloquean: deciden cómo se redacta el resultado (robusto vs. no concluyente).

Estado: **integridad verificada**.

## Limitaciones

- Años de último dato distintos entre países (se indican).

## Literatura relacionada

Referencias encontradas en Crossref por tema (metadatos reales con DOI; listadas como contexto, no como respaldo de los resultados de arriba).

- Islam (2022). *Analysing financial inclusion strategies in Bangladesh: a Global Findex perspective*. International Journal of Economic Policy in Emerging Economies. https://doi.org/10.1504/ijepee.2022.121350
- Dueñas Espinoza, Alcívar Flores de Valgas (2024). *La inclusión financiera en negocios artesanales: una mirada desde el Índice Global Findex*. Revista San Gregorio. https://doi.org/10.36097/rsan.v1i59.3214
- MAKARYAN, MKRTCHYAN, DALLAKYAN (2026). *Financial Inclusion in Armenia in the Context of "GLOBAL FINDEX"*. Economy and society. https://doi.org/10.52174/29538114_2026.1-41
- Prasanth (2026). *Does Digital Financial Connectivity Translate into Financial Inclusion for Women? Cross-Country Evidence from the Global Findex 2024*. International Journal For Multidisciplinary Research. https://doi.org/10.36948/ijfmr.2026.v08i04.83074
- Bzeouich (2026). *Digital Financial Inclusion and Resilience to Financial Shocks: Evidence for Inclusive Development from Global Findex Microdata in Low- and Middle-Income Economies*. Sustainability. https://doi.org/10.3390/su182412677

## Datos y procedencia

| Archivo | Fuente | Descargado | SHA-256 |
|---|---|---|---|
| `data/wb_FX.OWN.TOTL.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-30T10:01:04 | `9f7f6a663d6d76ce…` |
| `data/wb_FX.OWN.TOTL.40.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-30T10:01:05 | `f208ab1f6ec83a5c…` |
| `data/wb_FB.CBK.BRCH.P5.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-30T10:01:06 | `a761ba7ade91ab67…` |

Para repetirlo: `pip install -r requirements.txt && python codigo/correr.py inclusion-financiera`

¿Necesitas un análisis o un reporte así para tu negocio? [Reportes, flujo de caja y plantillas para pymes](https://bryan-roman-ai.github.io/servicios/)
