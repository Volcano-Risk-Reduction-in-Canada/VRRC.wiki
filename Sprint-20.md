# Sprint Notes

## VRRC Dashboard
- [ ] Click on volcano site link to site page - Drew
- [ ] Implement local and S3 raster tiles - Drew

## VRRC API
- [ ] Develop concept for storing static masks - Tim - backlogged
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps
- [ ] Add DEM entry to targets table - Tim  - backlogged
    - [ ] Storing of DEM data - Tim
- [ ] Implementing a observation log table - Tim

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
    - [ ] Generate at all zoom levels (hard code)
    - [ ] Test on Dash leaflet - Drew/Mandip
    - [ ] Test on S3 directly - Drew/Mandip

- [x] Upgrade docker image to Ubuntu 22.04 50% complete (gdal issue) - Mandip
    - [x] Upgrade to matching Gamma Version Nov 2022 
    - [x] utilize latest duap scripts

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles

## EODMS-CLI 
- [ ] script to automate adding new images to the SLC table - Drew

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
    - [x] PostGIS - blocked (RDS poorly documented, utilize Docker image)
        - [ ] Orphan EFS fix, use static EFS - Time
    - [ ] VRRC API 

    - [ ] VRRC InSAR-Hub - backlog 
    - [ ] S3 Buckets - backlog 
    - [ ] VRRC-Dashboard - backlog 
    - [ ] InSAR Hub - backlog 
    - [ ] IAM Roles, Security Groups etc., cloudwatch events etc. - backlog  

- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140/month as of Jan 29, 2024 


## Documenting & Reporting
- [ ] Flow chart for deformation checking and escalation 50% - Drew
- [ ] Milestone Report due end of Fiscal - Drew/Nick 
- [ ] Write Risky Ground article for SFU - Drew
- [ ] SSA Call for papers (North American Volcanism) - likely won't do


## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Reach out to W.Mackinnnon and Global Affairs Canada Re: AWS Dev Environment Processing
- [ ] Reach out to Hugo Drouin re: EODMS VAP API 
- [ ] Draft MOU with U-Bristol Research Team/COMET
- [ ] INSAR Data sharing EULA - Melanie/Drew

## Demos
- Mandip - Raider Test
- Tim    - VRRC InSAR Hub/VRRC API
- Drew   - DASH dashboard landing page/global volcano watch coverage
- Nick   - 


Scrum Notes:
Drew - DASH landing page and navigation
     - hung up on callback errors
     - EODMS CLI SLC population script
     - DUAP update PR review

Tim - Working on Postgis static EFS setup working - done
    - VRRC API container CDK 
    - Then back to InSAR hub

Mandip - Fixing PR review comments 
       - Updating duap changes integration into docker build
       - getting access to linux dev resources
       - working on rastertiles 

February 15th, 2024


February 20th, 2024
Mandip - Ubuntu upgrade, PR pending
       - Need to use latest duap_plot from Sergey
       - testing rastertiles
       - working on Raider

Tim - Working on CDK 
    - limitations to CDK
    - CDK deployment on pause 
    - refocusing on InSAR hub
        - auto fetch metadata from EODMS

Drew - added eodms-cli 
     - Mandip almost duap_insar_processor PR review
     - Writing up RiskGround SFU newsletter
     - wrapping dashboard landing page 
