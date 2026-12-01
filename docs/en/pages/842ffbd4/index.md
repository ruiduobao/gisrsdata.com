---
title: "IBGE: Brazil Municipality Boundaries 2025"
date: 2026-11-03 12:00:00
---

# IBGE: Brazil Municipality Boundaries 2025

<!-- imgpipe:hero -->
![IBGE: Brazil Municipality Boundaries 2025 sample image](/img/datasets/842ffbd4.jpg)

*Sample image from the Google Earth Engine data catalog (IBGE/MUNICIPIOS/V2025); © the data provider.*
<!-- /imgpipe:hero -->

Original name: IBGE: Brazil Municipality Boundaries 2025

## What this dataset is

The Instituto Brasileiro de Geografia e Estat&iacute;stica (IBGE) provides official
cartographic representations of the Brazilian territorial structure. This
dataset contains 5,573 spatial units representing the municipal mesh of
Brazil for the reference year 2025 (Malha Territorial 2025).

These 5,573 units comprise:
- 5,569 municipalities (including Boa Esperan&ccedil;a do Norte, MT, installed in 2025)
- 1 Federal District (Bras&iacute;lia)
- 1 State District (Fernando de Noronha)
- 2 state operational water bodies (Lagoa dos Patos and Lagoa Mirim)

Municipalities (munic&iacute;pios) are the smallest autonomous administrative
units in Brazil, each governed by a municipal administration (prefeitura and
c&acirc;mara municipal).

Note: Users performing regional aggregations should use the pre-aggregated
IBGE collections (e.g., `IBGE/IMEDIATAS/V2025`, `IBGE/INTERMEDIARIAS/V2025`,
`IBGE/UF/V2025`, `IBGE/REGIOES/V2025`) rather than running geometric unions
across all 5,573 polygons to ensure accuracy and consistency with official
hierarchies.

For more information on the methodology and technical specifications, visit
the [IBGE Municipal Mesh Documentation](https://www.ibge.gov.br/en/geosciences/territorial-organization/territorial-meshes/2786-np-municipal-mesh/18890-municipal-mesh.html).

## Coverage and time range

- Coverage: Brazil
- Time range: 2025-01-01 to 2026-01-01

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| CD_MUN | STRING | 7-digit Municipality Code |
| NM_MUN | STRING | Municipality Name |
| CD_RGI | STRING | 6-digit Immediate Geographic Region Code |
| NM_RGI | STRING | Immediate Geographic Region Name |
| CD_RGINT | STRING | 4-digit Intermediate Geographic Region Code |
| NM_RGINT | STRING | Intermediate Geographic Region Name |
| CD_UF | STRING | 2-digit State Code |
| NM_UF | STRING | State Name |
| SIGLA_UF | STRING | 2-letter State Abbreviation |
| CD_REGIAO | STRING | 1-digit Macro Region Code (1=Norte, 2=Nordeste, 3=Sudeste, 4=Sul, 5=Centro-Oeste) |
| NM_REGIAO | STRING | Macro Region Name |
| SIGLA_RG | STRING | Macro Region Abbreviation (N, NE, SE, S, CO) |
| CD_CONCURB | STRING | Conurbation Code |
| NM_CONCURB | STRING | Conurbation Name |
| AREA_KM2 | DOUBLE | Area in square kilometers |

## What you can use it for

- Brazilian administrative and statistical mapping
- Regional analysis and spatial statistics
- Territorial mesh reference

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('IBGE/MUNICIPIOS/V2025');
```

- Earth Engine ID: `IBGE/MUNICIPIOS/V2025`
- Providers: IBGE, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/IBGE_MUNICIPIOS_V2025

## License and citation

- License: proprietary
- Keywords: borders, boundaries, brazil, ibge, infrastructure-boundaries, table
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ESA WorldCereal AEZ v100](/en/pages/1c72ec66/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Country Boundaries](/en/pages/6acf3380/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, First-Level Administrative Units](/en/pages/b2ab3105/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, Second-Level Administrative Units](/en/pages/313e2d03/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
