# Condiciones para que las pymes de Ecuador usen IA, frente a la región

**Pregunta:** ¿Cómo está Ecuador en uso de internet, banda ancha, creación de empresas y crédito al sector privado frente a LATAM, EE. UU. y España?

*Bryan Román · Economista — análisis reproducible, 06-12-2026. Todos los números salen del código de este repositorio con datos públicos; nada se escribió a mano.*

![Gráfico](grafico.png)

## Hallazgos

- personas que usan internet (%): Ecuador 77,17 en 2024 (puesto 14 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 81,58); en 2010 era 29,03.
- suscripciones de banda ancha fija por 100 personas: Ecuador 17,25 en 2024 (puesto 10 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 17,22); en 2010 era 1,47.
- nuevas empresas registradas por 1.000 personas de 15-64: Ecuador 1,59 en 2024 (puesto 10 de 17 países de LATAM, EE. UU. y España; mediana latinoamericana 1,67); en 2010 era 0,58.
- crédito interno al sector privado (% del PIB): Ecuador 56,58 en 2024 (puesto 10 de 19 países de LATAM, EE. UU. y España; mediana latinoamericana 51,23); en 2010 era 27,08.

## Método

Último dato disponible por país y primer dato del periodo; ranking descendente.

## Comprobaciones automáticas

| Comprobación | Tipo | Resultado | Detalle |
|---|---|---|---|
| cobertura IT.NET.USER.ZS | integridad | ✅ | 19 países |
| cobertura IT.NET.BBND.P2 | integridad | ✅ | 19 países |
| cobertura IC.BUS.NDNS.ZS | integridad | ✅ | 17 países |
| cobertura FS.AST.PRVT.GD.ZS | integridad | ✅ | 19 países |

Las comprobaciones de *integridad* deben pasar para publicar. Las de *robustez* no bloquean: deciden cómo se redacta el resultado (robusto vs. no concluyente).

Estado: **integridad verificada**.

## Limitaciones

- No existe una encuesta oficial y pública de uso de IA en pymes de Ecuador; se miden condiciones habilitantes.
- Años de último dato distintos entre países (se indican).

## Literatura relacionada

Referencias encontradas en Crossref por tema (metadatos reales con DOI; listadas como contexto, no como respaldo de los resultados de arriba).

- Kumar, Kalse (2021). *WITHDRAWN: Usage and adoption of artificial intelligence in SMEs*. Materials Today: Proceedings. https://doi.org/10.1016/j.matpr.2021.01.595
- Landini, Machado (2026). *A systematic review on organizational adoption and performance constructs related to artificial intelligence in SMEs*. Discover Artificial Intelligence. https://doi.org/10.1007/s44163-026-01460-4
- Nolan, Zyglidopoulos (2024). *Ecosystem Theory and the Adoption of Artificial Intelligence in SMEs*. International Conference on AI Research. https://doi.org/10.34190/icair.4.1.3137
- Abdelkader (2026). *Artificial Intelligence Adoption in SMEs: Linking Adoption Conditions to Entrepreneurial Competitiveness*. International Conference on AI Research. https://doi.org/10.34190/icair.7.1.5694
- Naghili (2026). *Artificial Intelligence Adoption and Strategic Decision-Making in SMEs*. Porta Universorum. https://doi.org/10.69760/portuni.26110011

## Datos y procedencia

| Archivo | Fuente | Descargado | SHA-256 |
|---|---|---|---|
| `data/wb_IT.NET.USER.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-06T18:00:06 | `8105c4b29ea32a42…` |
| `data/wb_IT.NET.BBND.P2.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-06T18:00:07 | `0a153ddb9bc68c8e…` |
| `data/wb_IC.BUS.NDNS.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-06T18:00:07 | `08f3a869f7906634…` |
| `data/wb_FS.AST.PRVT.GD.ZS.json` | https://api.worldbank.org/v2/country/ARG;BOL;BRA;CHL;COL;CRI;DOM;ECU;GTM;HND;MEX;NIC;PAN;PER;PRY;SLV;URY;USA;ESP/indicat | 2026-12-06T18:00:08 | `e3a531614d049e47…` |

Para repetirlo: `pip install -r requirements.txt && python codigo/correr.py pymes-condiciones-digitales`

¿Quieres aplicar análisis reproducible, automatización o formación en IA en tu empresa? [Consultoría y formación en IA, datos y automatización](https://bryan-roman-ai.github.io/servicios/)
