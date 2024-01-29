# Sprint Notes

## VRRC Dashboard
- [ ] Populate landing page tables with most recent SLC date and beam 50% - Drew
- [x] Use CHIS FDSN to display recent seismicity - Drew

## VRRC API
- [x] API Route for most recent SLC - Tim 
- [ ] Develop concept for storing static masks - Tim - backlogged
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps
- [ ] Add DEM entry to targets table - Tim  - backlogged
    - [ ] Storing of DEM data - Tim


## DUAP-InSAR-Processor
- [ ] single command average coherence matrix production- backlog - Mandip
    - args: target, method

- [ ] Gacos atm correction - Mandip - On Pause
      - develop workflow to apply a single atmospheric correction - Mandip
      - [ ] Reprocess 2-3 beam stacks to get files for atm correction analysis: Nick - backlog
          - incidence angle in map coords
          - IFG in RDC
          - DEM in RDC
       - Open conversation with Gacos Dev team

- [ ] RAiDER Atmospheric Correction - Mandip
    - [x] Investigate use - Mandip
    - [ ] Generate test correction - Mandip
    - [ ] Document Weather model requirements - Mandip
        - [ ] ECMWF Costs
        - [x] Access to Environment Canada weather model - Nick

- [ ] Raster Tiles - Mandip
    - [x] auto create RGB Geotiff
    - [x] create raster tiles (gdal2tiles.py)
    - [ ] Generate at all zoom levels
    - [ ] Test on Dash leaflet
    - [ ] Test on S3 directly

- [ ] Upgrade docker image to Ubuntu 22.04 50% complete (gdal issue) - Mandip
    - [ ] Upgrade to matching Gamma Version Nov 2022 
    - [ ] utilize latest duap scripts

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles


## VRRC-InSAR-Hub 
- [ ] Implement EODMS product upload workflow
    - [ ] create database record in SLC table - 50%
    - [ ] Implement EODMS Ordering/Download
        - [ ] Flag to Ignore SpecialHandlingData
    - [ ] Download and move image product to S3
    - [ ] Create SQS job in AWS to start processing/
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance

## SAR Data Sources
- [ ] RCM MOU - Review - Drew

## System Architecture
- [ ] Dedicated AWS (Staging) Environment - backlog - Tim/Drew
- [ ] Automate CDK deployment
    - [x] PosGreSQL
    - [ ] PostGIS - blocked (RDS poorly documented, utilize Docker image)
    - [ ] S3 Buckets
    - [ ] VRRC-Dashboard
    - [ ] InSAR Hub
    - [ ] IAM Roles, Security Groups etc. 

- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140/month as of Jan 29, 2024 


## Documenting & Reporting
- [ ] Flow chart for deformation checking and escalation 50% - Drew
- [ ] Milestone Report due end of Fiscal
- [ ] SSA Call for papers (North American Volcanism)

## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Draft MOU with U-Bristol Research Team/COMET


## Demos
- Mandip - Ubuntu 22
- Tim    - CDK PostGIS
- Drew   - FDSN
- Nick   -


Scrum Notes:

January 16
Drew - Got FSDN Seismic events working on dashboard display

Mandip - Working on upgrading Ubuntu 22.04 in duap_insar_processor

Tim - Upgrading CHIS Gitlab environment
    - Fix API route ticket

January 18
Drew - Still workin FDSN visualization
     - Still blocked on slc date
     - Review on CSA global volcano watch

Tim - Working on API latest SLC issue 

Mandip - Testing Ubuntu 22.04 
       - New laptop specs
       - Need latest version of Gamma and DUAP
       - Prep for upcoming NISAR session


January 23

Tim - New version of targets table pushed to API
    - Putting together trip report for Re:Invent
    - back to CDK after that

Drew - Working on InSAR dashboard
     - Re-writing CNN automated detection script
     - NISAR Workshop
     - SSA Paper, discuss

Mandip - SSA paper
       - NISAR
       - Ubuntu 22 
       - Latest versions of DUAP and Gamma
       - RasterTiles
