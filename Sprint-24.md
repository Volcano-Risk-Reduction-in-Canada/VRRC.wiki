# Sprint Notes

## VRRC Dashboard
- [x] Implement local and S3 raster tiles - Mandip
        - Merge conflicts!
        - **IAM policy** 
- [ ] Observation Log UI - Mandip/Chloe
- [ ] Display full IFG network in time-series tab - Mandip
- [ ] Site page seismicity - Mandip
- [ ] Site page, current interferogram string not displayed - Mandip 
- [ ] Legends for overview/site page - Chloe
- [ ] Test latest dash version - Mandip
- [ ] Update summary table on page load - Chloe
- [ ] Bilingual dashboard - 
- [ ] Add GC upper left logo - 

## VRRC API
- [ ] Implementing a observation log table - Tim
- [ ] Interferogram and associated table - Tim 
        - [ ] Add orbitdatasource (Downlinked vs Definitive)
- [ ] Implement coherence matrix route - Tim 
- [ ] Implement potential pairs route - Tim 


## DUAP-InSAR-Processor
- [ ] Process backlog of rastertiles (landmass sandbox) - Mandip
- [ ] Convert config.ini to .env - Chloe 
- [ ] Github actions 
        - [ ] Action for Docker Container build
        - [ ] Flake8 and Pylint 
- [ ] General code refactor - Chloe
- [ ] Local InSAR processing test - Drew
- [ ] Check for downlinked orbits and run RCM_orb_filt.py
- [ ] CDK for running processor in Batch - Tim
- [ ] Insar sharing release + EULA - Mandip

## Docker-Geoserver
- Deprecate the use of geoserver - Drew 


## VRRC-InSAR-Hub 
- [ ] Flag to Ignore SpecialHandlingData in product upload - Tim
- [ ] Create Batch job in AWS to start processing - Tim
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance

## SAR Data Sources
- [ ] RCM MOU - Review backlog - Drew
- [ ] Add Mount Baker to processing stack - Drew/Mandip

## System Architecture
- [ ] Dedicated AWS (Staging) Environment - backlog - Tim/Drew
- [ ] Automate CDK deployment
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 

    - [x] VRRC InSAR-Hub - backlog 
    - [x] S3 Buckets - backlog 
    - [x] VRRC-Dashboard - backlog 
    - [ ] Batch process for Duap Insar Processor - Tim
    - [ ] IAM Roles, Security Groups etc., cloudwatch events etc. - backlog
- [ ] Reviewing AWS ProServe proposal
- [ ] Reviewing requirements for LZA

- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140 USD/month as of Jan 29, 2024 
    - [ ] Running $106 USD/month as of Feb 26, 2024 
    - [ ] Running $145 USD/month as of March 18, 2024
    - [ ] Running $154.67 USD/month as of April , 2024
    - [ ] Running $209.46 USD/month as of May , 2024
    - [ ] Running $248.00 USD/month as of June , 2024


## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew/Nick 


## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Reach out to Hugo Drouin re: EODMS VAP API 
- [ ] JV Cloud Costs from GSC to CHIS

## Demos
Mandip - Raster tile processing methodology / processing backlog / changes to dashboard
Chloe - 
Tim - API changes - Interferogram table / potential pairs / etc
Drew - Local testing of duap insar processor

## Scrum Notes:

### July 4th, 2024
**Tim**- Working through unit testing IFG table

**Drew** - Reviewing PR, working milestone

**Mandip**- Updating dashboard based on vrrc-dev API, new naming structure
       - Adding commits to seismic site page
       - Updating RCM orders - orbit source 

**Chloe** - Glacier footprints and legend functionality

### July 9, 2024
**Tim** - API unit testing logic 
    - Final routes for IFG table

**Chloe**- VRRC Dashboard legend 
      - legend and table show/hide buttons


**Mandip**- Seismic events in site page PR
       - updating orbit source
       - 

**Drew**- Reviewing PRs
     - Writing milestone report
     - Training Cost Centre 
     - Implementing GH Actions in duap-insar-processor 

### July 11, 2024
**Tim** - API unit testing logic 
        - Final routes for IFG table
        - query IFG based to beam mode
        - Will be in Booth street Friday regarding laptop issues

**Chloe** - VRRC Dashboard legend done and merged
          - Duap insar repo, working on deprecating config.ini file 
          - Tested duap docker container, works successfully 

**Mandip** - Meeting with AWS to discuss S3 bucket policy
	   - Possible IFGs in dashboard
           - Methodology for processing backlog of RasterTiles

### July 16, 2024
**Tim** - IFG table implemented in VRRC-API
        - Additional IFG table functions

**Mandip** - Visualize possible IFGs
           - Issue with RCM order at Kilauea
           - Rastertile backlog methodology
           - presigned URLs

**Chloe** - refactoring duap_insar_processor repo
          - remove config.ini
          - adding unit tests
 
**Drew** - code review
         - budget forecasting
         - writing dry reports
    

July 18th, 2024
**Tim** - SLC potential pairs
        - 5 most recent pairs

**Chloe** - working on converting start.sh to start.py

**Mandip** - Working on wildfire CHIS work
           - Rastertile backlog methodology
           - Pre-signed S3 urls

**Drew** - Presigned S3 urls 
         - Report writing
         - Budget 
         - 
July 23, 2024
**Tim** - implemented auto pairs route in API
        - API solution for coherence matrix

**Drew** - Preparing presentation to ADM/DM visit next week
         - AWS Pro Services contract 
         - Cloud Science Enablement Team - opening convo 
         
**Mandip** - CHIS related work 
           - Potential Pairs PR
           - InSAR sharing release
           - presigned URLs 
           - backlog of rastertiles


July 25, 2024
**Mandip** - Completed InSAR sharing release PR
           - Working on CHIS related work until Monday
           - Presigned URLs
           - RasterTile backlog

**Tim** - Working on potential and existing InSAR pairs in 
        - Copying over archive of interferograms
        - Cataloging interferograms in API

**Drew** - Reached out Science Cloud Enablement Team 
         - Prepping presentation for ADM visit 
         - Signed URLs today
         - Add duap_insar_processor github actions

July 30, 2024 
**Tim** - changes to IFG model in API/database
        - working on copying legacy IFG records into db

**Mandip** - CHIS work 
           - Rastertile backlog 
           - presigned URLs
           - Kilauea results

**Drew** - Delegation training
         - out this morning for health assessment
         - working on Milestone report 
         - Presentation on Friday ADM visit

August 1, 2024
**Tim** - Changes to IFG table live in Dev
        - importing existing IFG pairs into IFG records
        - potential SLC pairs route

**Mandip** - CHIS work
           - RasterTiles backlog processing
           - Starting on Pre-signed URLs
           - Process Kilauea 

**Drew** - Prepping presentation for SADM visit 
         - Signed URLs today
         - Add duap_insar_processor github actions
