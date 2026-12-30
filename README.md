<p align="center"><img src="assets/banner.svg" width="100%" alt="Census: 47,972 API endpoints for AI agents. agentpopulation.com."></p>

# Census API endpoints

**47,972 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,264 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Census_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 47,972.

Selection rule: rows whose title contains one of these words: `census, tract, tracts, censo, blockgroup`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Census_API_Endpoints_AgentPopulation_part01.csv.gz` | 47,972 |
| `data/Census_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Census_API_Services_AgentPopulation.csv` | 3,264 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Esri UK (ArcGIS Online) | services.arcgis.com | 11,656 |
| servicodados.ibge.gov.br | servicodados.ibge.gov.br | 2,853 |
| ArcGIS organization tuxY7TQIaDhLWARO | services6.arcgis.com | 1,614 |
| data.gov.sg | data.gov.sg | 720 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 708 |
| tigerweb.geo.census.gov | tigerweb.geo.census.gov | 691 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 683 |
| ArcGIS organization ycIuRaoIC4UuCDAS | services.arcgis.com | 544 |
| ArcGIS organization 9NvE8jKNWWlDGsUJ | services1.arcgis.com | 472 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 427 |

## Examples

- [ResNet, Streptococcus pyogenes, respiratory tract.](https://fohm-app.folkhalsomyndigheten.se/Folkhalsodata/api/v1/sv/A_Folkhalsodata/D_Antibiotika/Resistens/ResNet/mmData/gas.px) · fohm-app.folkhalsomyndigheten.se · 2026-12-16
- [Census ZIP Cod GeisingerData](https://services1.arcgis.com/HmwnYiJTBZ4UkySc/arcgis/rest/services/BlairCounty_Ayushman_FinalProject_WFL1/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization HmwnYiJTBZ4UkySc · 2026-12-17
- [Ctry Census NM 2030 1](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/Harrow_Census_NM_2030_1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-19
- [Census\_CommissionerDistrictBoundaries / Disability in Commissioner District](https://gis.anokacountymn.gov/anoka_gis/rest/services/Census_CommissionerDistrictBoundaries/MapServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.anokacountymn.gov · 2026-12-25
- [Census ACS Inner Join DC](https://services7.arcgis.com/2hYXmwteFLemN5bW/arcgis/rest/services/Census_ACS_Inner_Join_DC/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GIS Online at UCLA (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 47,047, xml 461, geojson 266, csv 198.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
