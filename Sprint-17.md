# Sprint Notes

## VRRC Dashboard
- [ ] Add AOI overlay homepage in Dashboard from VRRC-API - 50% - Drew
- [ ] Coherence and baseline plots not updating after InSAR processing - Drew

## VRRC API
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
- [x] RCM MOU - Brianna - Drew

## System Architecture
- [ ] Dedicated AWS (Staging) Environment - backlog - Tim/Drew
- [ ] Automate CDK deployment
    - [ ] VRRC-API and Database - deploying both and PosGreSQL to PostGIS
    - [ ] VRRC-Dashboard
- [ ] Develop rough cost estimate for API and DB - Tim


## Documenting & Reporting

## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Draft MOU with U-Bristol Research Team/COMET


## Demos
- Mandip - RasterTiles
- Tim    - CDK or InSAR-Hub with Metadata
- Drew   - VRRC Dashboard Homepage
- Nick   - New Home office colocation with Mandip


Scrum Notes:

Mandip - expenses submitted
       - working on rastertiles and 

Nicholas - Had to write in Perl

Tim - Working on CDK in VRRC-dev 
    - Testing with Cloud9 

Drew - RCM Standard Coverage Working Group Meeting
     - Working on Dashboard overview page, almost done
     - Meeting with NRCan IP - Eula for products almost done
     - Submitted ad-hoc for brava (Maybe try spotlight out) 
     - Re-processed Marapi Emergency data

December 19, 2023
Tim - AWS CDK Deployment for VRRC-API 
        - DB and API jumpbox

Mandip - Rastertiles no data issue fixed
       - older gdal version 
       - working on the projection misalignment

Nick - Packing and moving

Drew - VRRC Dashboard
     - Iceland volcano continuing to monitor closely

January 9, 2024
Drew - Watching Reykjanes deformation
     - Dashboard homepage 
     - COMET AI Model working
     - Working with NRCan Legal on EULA for sharing InSAR data

Tim - back today
    - working on cdk
         - postgres deployed
         - working on configuring postgis deployment
         - working on 

Mandip - getting latest gdal working on docker, not stable
       - working on latest stable gdal issue
       - trying later ubuntu versions
       - Raider

Nick - Back in ottawa
     - Working on Seiscom
     - Reading through material 

