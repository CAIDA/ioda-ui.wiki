- Test: https://test.v2.ioda.caida.org/
- Dev: https://dev.v2.ioda.caida.org/

| Website Piece | Estimation (hrs) | Range (hrs) |
|--|--|--|
| Table Component | 8 | 5.5 - 11 |
| XY Chart Component | 17 | 11.5 - 23 |
| Map Component | 8 | 5.5 - 11 |
| Stacked Horizon Component | 14 | 10 - 20 |
| Control Panel  Component | 28 | 18.5 - 37 |
| Global Setup | 8 | 5 - 10 |
| Home Page | 1 | 1 - 2 |
| Dashboard Page | 12 | 8.5 - 17 |
| Entity Page | 103 | 65.5 - 140 |
| **Total** | **195 hours** | **128 hours - 265 hours** |
| **Total (coding 8 hour days)** | **23 days** | **16 days - 33 days** |
| **Total (coding 7 hour days)*** | **27 days** | **18 days - 37 days** |
| **Date Completed (provided no days off)** | **Feb 12** | **Feb 03 - Feb 26** |

**to account for emails, meetings, discussions, etc*



## Table Component
|Average Estimation| Estimation Range  |
|--|--|
| 8 hrs | 5.5 - 11 hrs |
 - [ ] Put overallScore in summary table pop up *(1hr, 2hr)*
 - [ ] Grey out prev/next buttons when the limit is reached *(2 hr, 4hr)*
 - [ ] Display a message when returning no results, common with alerts and events *(0.5hr, 1hr)*
 - [ ] Add IP count column on summary table when entityType is an AS *(2hr, 4hr)*

## XY Chart Component
|Average Estimation| Estimation Range  |
|--|--|
| 17 hrs | 11.5 - 23 hrs |
 - [ ] Update XY Chart to display X axis in local timezone. *(1hr, 2hr)*
-  [ ] Fix title for XY chart section *(0.5hr, 1 hr)*
-  [ ] Make XY Chart height dynamic based on screen width *(1hr,2hr)*
-  [ ] Add option to normalize data *(2hr, 4hr)*
-   [ ] Apply data resolution to scale data down, and add a resolution legend to bottom left *(4hr, 8hr)*
-   [ ] Add zoom capability *(2hr, 4hr)*
-   [ ] Style lines to be thinner, with data points populated as dots, similar in style to v1 *(1hr, 2hr)*

## Map Component
|Average Estimation| Estimation Range  |
|--|--|
| 8 hrs | 5 - 10 hrs |
-   [ ] Update color scheme on map outages *(2hr, 4hr)*
-   [ ] Make height dynamic based on screen width *(2hr, 4hr)*
-   [ ] Add hover notes over entity outages that display entity name and score *(1hr, 2hr)*

## Stacked Horizon Component
|Average Estimation| Estimation Range  |
|--|--|
| 14 hrs | 10 - 20 hrs |
-   [ ] Sync up time series displayed with what's currently displayed on table when there is too much data to be able to display all. *(4h, 8h)*
    - Mostly an issue with ASNs on the Dashboard currently
-   [ ] Add more plot points/extend the hover effect of the plot line *(1hr, 2hr)*
-   [ ] Set up resolution scaling *(2hr, 4hr)*
-   [ ] Convert entity code to to be human readable *(1hr, 2hr)*
-   [ ] Ability to select which data sources are present *(1hr, 2hr)*
-   [ ] Allow hover data to be viewed across all bands when hovering on any part of the chart *(1hr, 2hr)*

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
-   [ ] Contemplate removing parameter to constrict max grid width (1hr, 2hr)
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
-   [ ] Get all entities with outages on map in tab to populate all data instead of only visible in table *(2hr, 4hr)*
-   [ ] Update Summary table to make additional api call once user gets to end of list via table pagination *(2hr, 4hr)*
        

## Entity Page
|Average Estimation| Estimation Range  |
|--|--|
| 103 hrs | 65.5 - 140 hrs |
-   [ ] Entity Page Title and Title for overview row (0.5hr, 1hr)
-   [ ] Add Loading state to all data-based visuals (1hr, 2hr)
-   [ ] Populate ASN Summary Table with relatedTo Entity information (1hr, 2hr)
    -   Need API update from Mingwei
-   [ ] Populate Region Map with relatedTo Entity information (2hr, 4hr)
    -   Need API update from Mingwei
-   [ ] Add full-size popup window component functionality (2hr, 4hr)
-   On Country Type/Region Type
    -   ASN Panel
        -   [ ] ASN Summary Table related to entity (1hr, 2hr)
        -   ASN Popup Content
            -   [ ] List of all ASNs in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
            -   [ ] Stacked Horizon Graph of all related ASes raw feeds sorted by Outage Data high score (8hr, 16hr)
    -   Region Panel
        -   [ ] Map with alert data of country/country of region (4hr, 8hr)
        -   Region Popup Content
            -   [ ] List of all Regions in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
                -   (entity’s country when region)
    -   [ ] Stacked Horizon Graph of all related regions raw feeds sorted by Outage Data high score (8hr, 16hr)
    -   [ ] Map of regional outages (4hr, 8hr)
    -   [ ] Divider to manage height of each visual (2hr, 4hr)
-   On AS Type
    -   Country Panel
        -   [ ] Country Summary table related to ASN (1hr, 2hr)
        -   Country Popup Content
            -   [ ] List of all Countries related to ASN in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
            -   [ ] Stacked Horizon Graph of all related countries raw feeds sorted by Outage Data high score (8hr, 16hr)
            -   [ ] Map of country outages (4hr, 8hr)
            -   [ ] Divider to manage height of each visual (2hr, 4hr)
    -   Region Panel
        -   [ ] Region Summary table related to ASN (1hr, 2hr)
        -   Region Popup Content
            -   [ ] Summary table of related Region outages to entity (1hr, 2hr)
                -   (entity’s country when region)
        -   [ ] List of all Regions related to ASN in style of the Summary Table sorted by highest outage score, with a new column to toggle visibility in the stacked horizon graph on and off (4hr, 8hr)
        -   [ ] Map of regional outages (4hr, 8hr)
        -   [ ] Divider to manage height of each visual (-hr, -hr)