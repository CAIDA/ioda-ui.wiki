- Test: https://test.v2.ioda.caida.org/
- Dev: https://dev.v2.ioda.caida.org/

| ❗Priority Website Piece | Estimation (hrs) | Range (hrs) |
|--|--|--|
| Table Component | 4 | 2.5 - 5 |
| Map Component | 3 | 2 - 4 |
| Global Setup | 1.5 | 1 - 2 |
| Dashboard Page | 8 | 6 - 10 |
| Entity Page | 101 | 70 - 132 |
| **Total (hours)** | **116.5 hours** | **79.5 hours - 151 hours** |
| **Total (days)** | **18 days** | **13 days - 22 days** |
| **Date Completed (provided no days off)** | **Feb 10** | **Feb 05 - Feb 19** |


## Table Component
|Average Estimation| Estimation Range  |
|--|--|
| 8 hrs | 5.5 - 11 hrs |
 - [ ] Put overallScore in summary table pop up *(1hr, 2hr)*
 - [ ] Grey out prev/next buttons when the limit is reached *(2 hr, 4hr)*
 - [ ] ❗Display a message when returning no results, common with alerts and events *(0.5hr, 1hr)*
 - [ ] ❗Add IP count column on summary table when entityType is an AS *(2hr, 4hr)*

## XY Chart Component
|Average Estimation| Estimation Range  |
|--|--|
| 17 hrs | 11.5 - 23 hrs |
-  [ ] Make XY Chart height dynamic based on screen width *(1hr,2hr)*
-  [ ] Add option to normalize data *(2hr, 4hr)*
-  [ ] Apply data resolution to scale data down, and add a resolution legend to bottom left *(4hr, 8hr)*

## Map Component
|Average Estimation| Estimation Range  |
|--|--|
| 8 hrs | 5 - 10 hrs |
-   [ ] Update color scheme on map outages *(2hr, 4hr)*
-   [ ] Make height dynamic based on screen width *(2hr, 4hr)*
-   [x] ❗Add hover notes over entity outages that display entity name and score *(2hr, 4hr)*

## Stacked Horizon Component
|Average Estimation| Estimation Range  |
|--|--|
| 1 hrs | 0.5 - 1 hrs |
-   [ ] Add styled divider to differentiate each series *(0.5h, 1h)*

## Control Panel Component
|Average Estimation| Estimation Range  |
|--|--|
| 28 hrs | 18.5 - 37 hrs |
-   [ ] Style calendar selector *(2hr, 4hr)*
-   [ ] Add timezone adjustor feature *(8hr, 16hr)*
-   [ ] Add recent session history feature *(8hr, 16hr)*
-   [ ] Add social links *(0.5hr, 1hr)*

## Global
|Average Estimation| Estimation Range  |
|--|--|
| 8 hrs | 5 - 10 hrs |
-   [ ] Add Dashboard button to nav (0.5hr, 1hr)
-   [ ] Create Footer Content (1hr, 2hr)
-   [ ] Update Favicon (0.5hr, 1hr)
-   [ ] ❗Remove parameter to constrict max-grid width (1hr, 2hr)
-   [ ] Google Setup (2hr, 4hr) 


## Home Page
|Average Estimation| Estimation Range  |
|--|--|
| 1 hr | 1 - 2 hrs |
-   [ ] Get home page blurb updated from Alberto *(0.5hr, 1hr)*
-   [ ] Link cards to partner website *(0.5hr, 1hr)*

## Dashboard Page
|Average Estimation| Estimation Range  |
|--|--|
| 12 hrs | 8.5 - 17 hrs |
-   [ ] Add icons for view changer *(1hr, 2hr)*
-   [ ] Add modal feature for tab *(2hr, 4hr)*
-   [ ] Add Loading state to all data-based visuals *(1hr, 2hr)*
-   [ ] Update page title to reflect time period *(0.5hr, 1hr)*
-   [ ] ❗Update Summary table to make additional api call once user gets to end of list via table pagination *(2hr, 4hr)*
-   [ ] ❗Update UI with new api updates for populating events in stacked horizon time series *(2hr, 4hr)*
-   [x] ❗host leaflet stylesheet locally *(2hr, 4hr)*      

## Entity Page
|Average Estimation| Estimation Range  |
|--|--|
| 103 hrs | 65.5 - 140 hrs |
-   [ ] ❗Populate ASN Summary Table with relatedTo Entity information (2hr, 4hr)
-   On Country Type/Region Type
    -   ASN Panel
        -   [ ] ❗ASN Summary Table related to entity (2hr, 4hr)
        -   ASN Popup Content
            -   [ ] ❗List of all ASNs in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
            -   [ ] ❗Stacked Horizon Graph of all related ASes raw feeds sorted by Outage Data high score (8hr, 16hr)
    -   Region Panel
        -   [ ] ❗Map with alert data of country/country of region (4hr, 8hr)
        -   Region Popup Content
            -   [ ] ❗List of all Regions in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
                -   (entity’s country when region)
    -   [ ] ❗Stacked Horizon Graph of all related regions raw feeds sorted by Outage Data high score (8hr, 16hr)
    -   [ ] ❗Map of regional outages (4hr, 8hr)
    -   [ ] Divider to manage height of each visual (2hr, 4hr)
-   On AS Type
    -   Country Panel
        -   [ ] ❗Country Summary table related to ASN (2hr, 4hr)
        -   Country Popup Content
            -  [ ] ❗List of all Countries related to ASN in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
            -  [ ] ❗Stacked Horizon Graph of all related countries raw feeds sorted by Outage Data high score (8hr, 16hr)
            -  [ ] ❗Map of country outages (4hr, 8hr)
            -  [ ] Divider to manage height of each visual (2hr, 4hr)
    -   Region Panel
        -   [ ] ❗Region Summary table related to ASN (2h, 4hr)
        -   Region Popup Content
            -   [ ] ❗Summary table of related Region outages to entity (2hr, 4hr)
                -   (entity’s country when region)
        -   [ ] ❗List of all Regions related to ASN in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
        -   [ ] ❗Map of regional outages (4hr, 8hr)
        -   [ ] Divider to manage height of each visual (-hr, -hr)