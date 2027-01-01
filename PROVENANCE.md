# Pack provenance

**Generated for contract `0.60.0`.** One row per credit the API can attach to a response. It is generated from the same objects the deployment serves credits from, so it cannot disagree with the wire: if a credit moves, this file moves with it or the build fails.

**A host matches a credit on `source` or on `text`.** Both are pinned: neither moves without a changelog entry and a note to the hosts who match on them. `license` and `url` are recorded for your own compliance reading and are not matched on.

| Holder (`source`) | Credit (`text`) | Licence | Source |
|---|---|---|---|
| geoBoundaries | `Boundaries via geoBoundaries (gbOpen), after OCHA ROSEA` | CC BY 3.0 IGO | [www.geoboundaries.org](https://www.geoboundaries.org/) |
| GeoNames | `© GeoNames` | CC BY 4.0 | [www.geonames.org](https://www.geonames.org/) |
| Google Open Buildings | `© Google Open Buildings` | CC BY 4.0 | [sites.research.google](https://sites.research.google/gr/open-buildings/) |
| Municipal Demarcation Board | `Administrative boundaries: Municipal Demarcation Board, South Africa` | MDB open data; attribute the Municipal Demarcation Board | [www.demarcation.org.za](https://www.demarcation.org.za/) |
| OCHA | `Boundaries via OCHA Common Operational Datasets (Field Information Services Section)` | CC BY-IGO | [data.humdata.org](https://data.humdata.org/dataset/cod-ab-zwe) |
| OpenStreetMap contributors | `© OpenStreetMap contributors` | Open Database License (ODbL) 1.0 | [www.openstreetmap.org](https://www.openstreetmap.org/copyright) |
| Statistics South Africa | `Boundaries © Statistics South Africa, Census 2011 main place / sub-place framework` | Stats SA copyright and licensing terms; not resold as a standalone product | [www.statssa.gov.za](https://www.statssa.gov.za/) |
| Statistics South Africa | `Boundaries © Statistics South Africa, Census 2022 main place / sub-place framework` | Stats SA copyright and licensing terms; not resold as a standalone product | [www.statssa.gov.za](https://www.statssa.gov.za/) |
| Survey of India | `© Survey of India, Administrative Boundary Database` | Permission confirmed 2026-10-15/16 and 2026-12-02: analysis permitted without prior permission; no alteration, modification or redistribution of the geometry; acknowledgement required; NGP 2022 | [surveyofindia.gov.in](https://surveyofindia.gov.in/pages/administrative-boundary-data-base-abdb-) |
| Urban Redevelopment Authority | `Contains information from URA Master Plan Subzone Boundary, made available under the terms of the Singapore Open Data Licence version 1.0` | Singapore Open Data Licence version 1.0: use, modify and adapt, including derived analyses, commercially or non-commercially; acknowledgement required | [data.gov.sg](https://data.gov.sg/open-data-licence) |
| U.S. Census Bureau | `Population and housing units: U.S. Census Bureau, 2020 Decennial Census, Demographic and Housing Characteristics` | No copyright: a work of the United States Government, Title 17 U.S.C. Section 105, confirmed by the Geography Division on 2026-12-14. Cite the Census Bureau as the source. Free to produce data for their geographies and share it with third parties. The Geography Division confirmed on 2026-12-18 that this citation satisfies their criteria. Nothing is outstanding with the Bureau | [www.census.gov](https://www.census.gov/programs-surveys/decennial-census/decade/2020/2020-census-results.html) |
| U.S. Census Bureau | `Boundaries: U.S. Census Bureau, TIGER/Line® Shapefiles, 2026` | No copyright: a work of the United States Government, Title 17 U.S.C. Section 105, confirmed by the Geography Division on 2026-12-14. Cite the Census Bureau as the geography source; TIGER/Line is their registered trademark. The Census Data API terms of service do NOT reach the shapefile downloads. The section 1.1 repackaging statement was confirmed complete by the Geography Division on 2026-12-18 -- a repackager must display it, and from 0.57.0 it is on this credit as `repackaging_statement` rather than something to ask for. Nothing is outstanding with the Bureau | [www.census.gov](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) |
| Zimbabwe National Statistics Agency | `Administrative boundaries: Zimbabwe National Statistics Agency (ZimStat)` | Reaches us under OCHA's CC BY-IGO Common Operational Dataset cod-ab-zwe; attribute ZimStat | [www.zimstat.co.zw](https://www.zimstat.co.zw/) |

## Statements some holders require

Where a holder requires particular wording rather than a credit line alone, it is here in full. These are the holder's terms, not ours.

### Statistics South Africa

> Fascia uses the official Statistics South Africa ("Stats SA") Census 2011 placename geographic framework as the underlying spatial reference layer, acknowledges Stats SA as the source and rights holder of that placename framework, and confirms that the placename boundaries are not supplied, sold, or charged for as a standalone product but are made available only in accordance with Stats SA's applicable copyright and licensing terms; any fees charged by Fascia relate solely to Fascia's proprietary data, analysis, outputs, or other value-added commercial content created by Fascia and spatially linked to the placename boundary framework.

### Statistics South Africa

> Fascia uses the official Statistics South Africa ("Stats SA") 2022 placename geographic framework as the underlying spatial reference layer, acknowledges Stats SA as the source and rights holder of that placename framework, and confirms that the placename boundaries are not supplied, sold, or charged for as a standalone product but are made available only in accordance with Stats SA's applicable copyright and licensing terms; any fees charged by Fascia relate solely to Fascia's proprietary data, analysis, outputs, or other value-added commercial content created by Fascia and spatially linked to the placename boundary framework.

### U.S. Census Bureau

> Copyright protection is not available for any work of the United States Government (Title 17 U.S.C., Section 105). Thus, you are free to reproduce census materials as you see fit. We would ask, however, that you cite the Census Bureau as the source. Counts are from the 2020 Decennial Census and are reported against boundaries of a later vintage; no warranty, expressed or implied, is made with regard to their accuracy, and no liability is assumed by the United States Government in general, or the Census Bureau specifically.

### U.S. Census Bureau

> Copyright protection is not available for any work of the United States Government (Title 17 U.S.C., Section 105). Thus, you are free to reproduce census materials as you see fit. We would ask, however, that you cite the Census Bureau as the source. TIGER/Line® is a registered trademark of the Census Bureau. No warranty, expressed or implied, is made with regard to the accuracy of the data in the TIGER/Line Shapefiles, and no liability is assumed by the United States Government in general, or the Census Bureau specifically, as to the positional or attribute accuracy of the data. The boundary information in the TIGER/Line Shapefiles is for statistical data collection and tabulation purposes only. Their depiction and designation for statistical purposes does not constitute a determination of jurisdictional authority or rights of ownership or entitlement and are not legal land descriptions.

## What this file is not

It is the chain, not the working record. Our internal notes on each layer -- how a dump was obtained, what we found in it, what we have asked its publisher -- are not published, and some of that correspondence is open. If you need the provenance of a particular layer in more detail than the row above, ask.
