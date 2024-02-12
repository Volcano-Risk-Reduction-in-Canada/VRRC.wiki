# Sprint Notes

## VRRC Dashboard
- [ ] Populate landing page tables with most recent SLC date and beam 75% - Drew
- [x] Style Volcano monitoring sites - Drew 
- [ ] Click on volcano site link to site page 
- [x] Use CHIS FDSN to display recent seismicity - Drew

## VRRC API
- [ ] Develop concept for storing static masks - Tim - backlogged
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps
- [ ] Add DEM entry to targets table - Tim  - backlogged
    - [ ] Storing of DEM data - Tim
- [ ] Implementing a observation log table - Tim - backlog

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
    - [ ] VRRC API 

    - [ ] VRRC InSAR-Hub - backlog 
    - [ ] S3 Buckets - backlog 
    - [ ] VRRC-Dashboard - backlog 
    - [ ] InSAR Hub - backlog 
    - [ ] IAM Roles, Security Groups etc. - backlog  

- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140/month as of Jan 29, 2024 


## Documenting & Reporting
- [ ] Flow chart for deformation checking and escalation 50% - Drew
- [ ] Milestone Report due end of Fiscal - Drew/Nick 
- [ ] SSA Call for papers (North American Volcanism) - likely won't do


## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Draft MOU with U-Bristol Research Team/COMET
- [ ] INSAR Data sharing EULA - Melanie/Drew

## Demos
- Mandip - Ubuntu 22
- Tim    - CDK ECS
- Drew   - DASH dashboard landing page
- Nick   - 


Scrum Notes:

January 30, 2024
Tim - Working on CDK ECS infrastructure 
    - Other CHIS work, GitLab upgrade 

Mandip - Working on Ubuntu 22 upgrade libgdal missing file issue

Drew - Final draft of EULA
     - Working on Global Volcano coverage
     - Dashboard updates
     - eodms script put new SLC record API

February 1, 2024

February 6, 2024
Drew - Dashboard homepage update
     - EODMS CLI slc record creation script
     - Article writing and slides for Melanie

Tim - Working on CDK ECS infrastructure 
    - Dentist Appointment Feb 6 from 1:30-3:30 PM (Ottawa time) 

Mandip - Working on Ubuntu 22 upgrade - issues with shift in upgraded version

