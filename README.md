<p align="center"><img src="assets/banner.svg" width="100%" alt="Protected areas: 14,329 API endpoints for AI agents. agentpopulation.com."></p>

# Protected areas API endpoints

**14,329 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,139 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Protected_areas_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 14,329.

Selection rule: rows whose title contains one of these words: `protected, conservation, reserve, reserves, refuge`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Protected_areas_API_Endpoints_AgentPopulation_part01.csv.gz` | 14,329 |
| `data/Protected_areas_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Protected_areas_API_Services_AgentPopulation.csv` | 3,139 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| The Nature Conservancy (ArcGIS Online) | services.arcgis.com | 185 |
| ArcGIS organization 0BLakgVcDpWpuh4i | services1.arcgis.com | 130 |
| mdgeodata.md.gov | mdgeodata.md.gov | 122 |
| FAMIS (ArcGIS Online) | services.arcgis.com | 114 |
| GREATER LONDON AUTHORITY (ArcGIS Online) | services.arcgis.com | 106 |
| gis.chesapeakebay.net | gis.chesapeakebay.net | 105 |
| geospatial.alberta.ca | geospatial.alberta.ca | 105 |
| ArcGIS organization b5ADKIcWivL5vNaV | services2.arcgis.com | 104 |
| opendata.maryland.gov | opendata.maryland.gov | 97 |
| World Wide Fund for Nature (ArcGIS Online) | services1.arcgis.com | 95 |

## Examples

- [Community protected areas](https://data.opendevelopmentmekong.net/api/3/action/datastore_search?resource_id=98b22382-c841-4b12-894d-a161a90c0366&limit=5) · data.opendevelopmentmekong.net · 2026-12-16
- [AG 463 TayCities Conservation Areas](https://services9.arcgis.com/eNX73FDxjlKFtCtH/arcgis/rest/services/AG_463_TayCities_Conservation_Areas/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Jacobs ArcGIS Online (ArcGIS Online) · 2026-12-19
- [PUBLIC LAND CONSERVATION](https://services6.arcgis.com/abFPHwx7aKqKURgi/arcgis/rest/services/BHB_GIS_Inventory_Public_gdb/FeatureServer/19/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization abFPHwx7aKqKURgi · 2026-12-19
- [Conservation Activity Recording results](https://services-eu1.arcgis.com/Y9jgVEvgymHqAYPW/arcgis/rest/services/survey123_5f7d70b8c16c4f17a5f76609053db350_results/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · The Wildlife Trusts (ArcGIS Online) · 2026-12-20
- [WT\_TMDL/HWHQW\_2021\_WTM\_Ext / Conservation Opportunity Area (Stream & River Lengt](https://dnrmaps.wi.gov/arcgis/rest/services/WT_TMDL/HWHQW_2021_WTM_Ext/MapServer/39/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · dnrmaps.wi.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 13,640, geojson 283, xml 266, csv 140.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
