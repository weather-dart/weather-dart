# ALMANAC — Pre-History Source Map
Version: 0.2
Scope: 1600–1950
Working location: CURRENT
Map type: Source/provenance map, not an observational weather map
Prepared: 17 December 2026
Status: Initial inventory transferred from the working scan; source-by-source revalidation remains open.

## Mission rule: observations only

The observational layer may contain only actual weather observations originating in an identified source. A value may enter that layer only when the underlying observation record has been retrieved and inspected sufficiently to establish its provenance, observation time, location or spatial support, variable, units, and native reporting resolution.

The following are never to be represented as direct observations:
- Reanalysis or model-generated values.
- Interpolated, gridded, or spatially reconstructed values.
- Homogenized or adjusted values unless retained in a separately labelled derived layer.
- Estimates, inferred values, gap fills, or values copied from secondary descriptions without access to the underlying record.

Derived products may be catalogued in a separate comparison layer. They must never be merged silently with direct observations. A catalogue entry, paper abstract, dataset description, or download listing is not itself an observation.

## Access status

- **A — Data inspected:** Actual numerical observation records or original source images have been opened and inspected.
- **B — Download identified:** A public data package or archive is identified, but its underlying contents have not yet been retrieved and inspected.
- **C — Source documented; access pending:** The source is documented, but usable underlying records have not yet been accessed.
- **D — Derived/comparison only:** A reconstruction, reanalysis, homogenized product, or other derived product. Excluded from the direct-observation layer.

Status labels below reflect the prior working scan, not a new independent download audit during this repository transfer. Where the prior scan distinguished file access from actual data inspection, that distinction is retained. Before any records are ingested, each source must pass the observation-level gate above.

## Source register

### Marine observations

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| ICOADS — International Comprehensive Ocean-Atmosphere Data Set | 1662 onward | Individual marine-platform reports; irregular times and positions; also gridded summaries | A — individual-observation archive opened/listed in prior scan | Prefer individual reports. Preserve ship/platform, time, position, original report and source flags. Gridded summaries are derived, not direct observations. |
| CLIWOC — Climatological Database for the World's Oceans | 1662–1855 | Transcribed ship-logbook observations; irregular entries | B — public data package identified | 287,114 transcribed observations reported. Retain original terminology and voyage context; transcription is not the original manuscript. |
| East India Company logbooks (NOAA/British Library material) | Catalogue title: 1789–1834; usable dataset period reported as 1798–1834 | Digitized ship logbooks; noon position and weather/instrument observations | B — digitized dataset documented; files not yet retrieved in prior scan | Resolve the 1789 versus 1798 start-date discrepancy from actual files/metadata before use. |

### European land observations

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| Paris historical temperature series | 1658 onward | Daily/monthly temperature series | C — description and supplement listing checked; spreadsheet not retrieved | Verify actual file and underlying source construction before ingestion. |
| HadCET — Central England Temperature | Monthly 1659 onward; daily 1772 onward; max/min daily from 1878 | Regional temperature series, monthly/daily | A — actual monthly text data opened | Regional series, not a point station. Preserve series definition and adjustment history. |
| HIST-DAILY — European historical daily/sub-daily observations | 1658–1899 | Harmonized daily/sub-daily series from multiple stations | B — public record and file listings identified; version/file access needs recheck | Approx. 1,800 series / 480 locations reported. Retain station-level source metadata, flags and version. Do not treat harmonized series as raw originals. |
| Stockholm historical observations | Observations from 1754; digitized series from 1756 onward | Original/digitized observations; commonly two or three readings daily in early periods | A — public data listings and separate data files identified | Observation frequency changes over time; preserve original units and schedule. |
| Uppsala historical observations | 1722 onward | Daily records, commonly two or three observations daily | C — historical source and scientific description checked; standalone raw-data file not verified | Reliability and source quality vary; do not assume homogeneous coverage. |
| HadUKP — UK regional precipitation | England/Wales monthly from 1766; daily series from 1931 | Regional area-averaged precipitation | A — downloadable text files opened/identified | Regional aggregates, not individual station observations. Keep separate from station-level raw data. |

### Asian observations

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| Hirosaki Clan Government Diaries, Japan | 1661–1868 | Daily written weather descriptions | A — period files/downloads identified in prior scan | Documentary observations, not necessarily instrumental. Preserve original text and terminology. |
| Dejima/Nagasaki diaries and related records | 1700–1860 | Daily written weather descriptions; selected instrumental observations | A — data files and terminology documentation listed | KNMI/JCDP extractions vary in temporal completeness. Do not infer full daily coverage from diary date range. |
| Madras Observatory | 1810 (identified record) | Multiple daily barometer/thermometer readings, rain gauge, wind and remarks | C — manuscript catalogue and description checked; numerical files not retrieved | Local observatory record; catalogue evidence is not yet ingested data. |
| Colaba Observatory, Bombay | 1841 onward (specific records identified) | Daily, hourly and half-hourly manuscript observations | C — catalogue and descriptions checked; digitized numerical data not retrieved | High cadence at a particular observatory does not imply regional/global cadence. |
| China meteorological publications | 1872–1951 | Historical reports; monthly publications; related daily instrumental dataset reported for 1912–1951 | A/B — archive/publication records accessible; daily dataset requires separate retrieval | Distinguish publication archive from the underlying station dataset. Verify files and station provenance. |

### American observations

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| Jefferson weather records | 1776–1826 | Daily personal observations, multiple locations | A — digital edition, manuscript images/transcriptions and CSV download identified | Distinguish Jefferson's own measurements from copied or externally reported observations. Coverage includes gaps and duplicate records. |

### Caribbean observations

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| KNMI Caribbean historical datasheets | 1896–1946 | Original station observation sheets; sub-daily schedules vary | B — public image archive identified; numerical transcription incomplete | Image sheets are primary-source evidence. Preserve station, date, sheet image and transcription status. Data-rescue progress was reported as limited. |

### Global station collections

| Source | Reported coverage | Record type / resolution | Prior scan access status | Notes |
|---|---:|---|---|---|
| GHCN-M — Global Historical Climatology Network Monthly | Some station series from 1701 onward | Monthly station temperature; separate precipitation product | B — NOAA files/inventory/documentation identified | Aggregated collection; trace original station sources and version. Monthly values are observations only insofar as their source provenance supports that claim. |
| GHCN-Daily | Station-dependent; early records include 1830s | Daily station summaries: temperature, precipitation, snow | A — NOAA station files/documentation identified | Station coverage and variables vary. Inspect station-level files and source flags. |
| ISD / Global Hourly | Some station records from 1901 | Hourly/synoptic surface reports | A — archive and download route identified | Retrospective compilation; digitization date may differ greatly from observation date. Station archive volume is not equivalent to contemporaneous network coverage. |

### Derived / comparison layer — never direct observations

| Product | Reported coverage | Product type | Status | Rule |
|---|---:|---|---|---|
| Berkeley Earth historical temperature products | Land summaries from 1750; global products from 1850 | Raw-source station products, homogenized series and gridded products depending on file | D | Keep each product type distinct. Only inspectable original station observations with provenance may be considered for the observational layer. |
| NOAA 20th Century Reanalysis | 1806 onward | Model-based historical reconstruction, gridded fields | D | Comparison only. Never treat grid-cell values as direct measurements. |

## Relationship structure

- **Marine network:** ICOADS, CLIWOC and East India Company logbooks overlap in period and subject. Investigate duplicate/shared original observations and voyage-level provenance; do not assume independent corroboration.
- **European land network:** Paris, HadCET, Stockholm, Uppsala and HIST-DAILY overlap in time and may share underlying station records. Trace source lineage before counting records as independent.
- **Asian documentary/instrumental network:** Hirosaki and Dejima provide written descriptions; Madras and Colaba provide instrument records; China publications and station datasets add later regional coverage. Keep documentary descriptions separate from instrument measurements.
- **American network:** Jefferson's multi-location diaries provide a documentary/personal-observation branch; distinguish firsthand readings from copied reports.
- **Caribbean network:** Original observation sheets provide a route from manuscript images to future transcription and quality review.
- **Global compilations:** GHCN and ISD may repackage records found in regional or national archives. Treat them as access/discovery pathways until source lineage and duplication are resolved.

## Required record-level fields before ingestion

For every observation or source image, preserve as available:
1. Source identifier, archive, dataset/version, file name and stable URL or accession.
2. Original observer, station/platform, instrument and source document.
3. Observation timestamp exactly as supplied; calendar/time-zone convention and any ambiguity.
4. Location as supplied, including moving platform positions and coordinate uncertainty.
5. Variable name, original value, original unit, and any separately stored standardized value.
6. Native reporting cadence and actual timestamp; do not infer missing reports.
7. Quality flags, transcription status, uncertainty, missingness and known source limitations.
8. Digitization/transcription date separately from observation date.
9. Any transformation, correction, homogenization or aggregation as a separate derived record with method and lineage.

## Scan boundaries and open work

- Scan period: 1600–1950. The endpoints are survey boundaries, not claims that observations began in 1600 or that all networks changed at 1950.
- Continue geographic discovery, especially South America, Africa, India beyond the observatories already identified, and Australia.
- Revalidate every source's current access and retrieve/inspect actual files before data ingestion.
- Audit temporal cadence and geographic coverage separately by source, station, variable and period.
- Resolve known metadata discrepancies, including the East India Company 1789/1798 start date.
- Identify duplicate records across regional archives and global compilations.
- Preserve gaps. Do not interpolate or reconstruct observations in the direct-observation layer.

## Governing rule

**ALMANAC maps what was actually observed, where, when, how, and how often. If the underlying observation cannot be accessed and verified, it remains a source lead—not an observation in the map.**
