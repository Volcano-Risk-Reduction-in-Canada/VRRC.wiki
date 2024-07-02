# Sprint Notes

## VRRC Dashboard
- [x] Implement local and S3 raster tiles - Mandip
        - Duap bug for rastertiles
        - Merge conflicts!
        - **IAM policy** 
- [ ] Observation Log UI - Mandip/Chloe
- [x] Display full IFG network in time-series tab - Mandip
- [x] Site page seismicity - Mandip
- [x] Seismicity map not updated on page load - Chloe
- [x] Site page, current interferogram string not displayed - Mandip 
- [ ] Test latest dash version - 
- [ ] Depricated config.ini in favor of .env - Chloe
- [ ] General refactoring of dashboard python scripts - Chloe
- [x] Github actions for testing Dockerfile 

## VRRC API
- [ ] Implementing a observation log table - Tim
- [x] Interferogram and associated table - Tim 


## DUAP-InSAR-Processor
- [x] Raster Tile processing bug Mercator projection - Mandip
- [ ] Formalize duap-insar-processor DevOps - Tim
- [ ] Convert config.ini to .env
- [x] Test Batch processing workflow in vrrc-dev - Drew

## Docker-Geoserver
- Deprecate the use of geoserver - Drew 


## VRRC-InSAR-Hub 
- [ ] Implement EODMS product upload workflow
    - [x] create database record in SLC table
    - [x] Implement EODMS Ordering/Download
        - [ ] Flag to Ignore SpecialHandlingData
    - [x] Download and move image product to S3
    - [ ] Create Batch job in AWS to start processing
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance

## SAR Data Sources
- [ ] RCM MOU - Review backlog - Drew
- [x] Approved request RCM data on 12 day revisit for Mt Baker

## System Architecture
- [ ] Dedicated AWS (Staging) Environment - backlog - Tim/Drew
- [ ] Automate CDK deployment
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 

    - [x] VRRC InSAR-Hub - backlog 
    - [x] S3 Buckets - backlog 
    - [x] VRRC-Dashboard - backlog 
    - [ ] IAM Roles, Security Groups etc., cloudwatch events etc. - backlog  

- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140 USD/month as of Jan 29, 2024 
    - [ ] Running $106 USD/month as of Feb 26, 2024 
    - [ ] Running $145 USD/month as of March 18, 2024
    - [ ] Running $154.67 USD/month as of April , 2024
    - [ ] Running $209.46 USD/month as of May , 2024
    - [ ] Running $248.00 USD/month as of June , 2024


## Documenting & Reporting
- [x] Flow chart for deformation checking and escalation 50% - Drew
- [ ] Milestone Report due end of Fiscal - Drew/Nick 


## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA - Drew/Nick
    - [x] High Frequency   - 
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Reach out to Hugo Drouin re: EODMS VAP API 
- [ ] Draft MOU with U-Bristol Research Team/COMET
- [x] INSAR Data sharing EULA - Melanie/Drew

## Demos
Mandip - 
Chloe - 
Tim - 

## Scrum Notes:

### June 4, 2024
**Drew** - Orientation with Chloe
     - M2 report document
     - Missing commits from Dashboard
     - Looking at deploying on VRRC-dev

**Mandip** - fixing DUAP generate rastertiles script
       - PR for InSAR dashboard
       - TCP for EarthScope


### June 6, 2024
**Drew** - Getting Chloe up and running
     - Working Milestone-2 
     - Reaching out to AWS
     - 

**Tim** - wrapping up InSAR hub and CDK 
    - Next steps - Dashboard running in CDK
    - InSAR pair generation logic

**Mandip** - PR for DUAP - merged and approved
       - Nearing rastertiles PR for InSAR dashboard
       - Continuing with site page seismicity
       - Adding current IFG 

### June 11, 2024
Tim - Dashboard app running in VRRC-DEV
    - In ECS Fargate, documented in CDK
    - Task for Dashboard app - migrate config.ini to .env 
    - Working on Getting IFG table in API

**Mandip** - Sent PR for RasterTiles - done
       - Site page seismicity - working through bugs
       - Adding IFG string
       - Full IFG in timeseries tab
       - Reviewing ad-hoc orders

**Drew** - Waiting to follow up AWS 
     - RCM 
     - Follow up CSA image quality team 
     - Milestone-2 report

**Chloe** - Fixed EQ seismicity on page load - done
      - Looking at adding glacier footprints from GEO.ca

### June 13, 2023
Tim - Working on API
    - Logic for IFG metadata
    - implementing route for possible pairs

**Mandip** - PR for seismicity on site page with IFG string
       - Sent RCM OHS order for iceland 
       - Visualizing full IFG network

**Chloe** - Working on config.ini to .env
      - PR open
      - Changes requested

**Drew** - Presenting RCM Standard Coverage 
     - Series meeting with CHIS Reid, AWS 
     - Field next 1.5 weeks

### June 18, 2023
Tim - Working on API
    - Logic for IFG metadata 
    - Unit testing

**Mandip** - CHIS related work
       - Visualizing full IFG network
       - Virtual Conference next week (June 25-27)

**Chloe** - Working on config.ini to .env
      - Almost finished edits requested
      - Github action

**Drew** - In the field

### June 20, 2023

**Tim** - Working on API
    - Logic for IFG metadata 
    - Works successfully
    - Out of office morning June 20 appointment

**Mandip** - Continued CHIS related work
       - Visualizing full IFG network works
       - Issues with gen InSAR pairs duap script, debugging
       - Virtual Conference next week (June 25-27)

**Chloe** - Github action docker build PR ready
      - Blocker with config.ini, more testing after this PR is approved and merged to main
      - Found 2 duplicate scripts in duap repo - calcAvgCoh.py and genAvgCohMatrix.py 
      - Intermittent issues with wifi/internet in office

**Drew** - In the field

### June 25, 2023

**Tim** - Working on API
    - Logic for IFG metadata and integrating it into VRRC API
    - Merged Chloe's PR into main

**Mandip** - Mostly busy with NSF SAGE/GAGE Virtual Workshop (June 25-27)
       - Time permitting: Go through PR comments regarding IFG pair bugfix
       - Time permitting: Work on improving security of S3 tiles bucket policy in VRRC-DEV account

**Chloe** - Github action docker build PR is fully complete
      - config.ini to .env PR is fully complete and approved
      - Duplicate scripts have been removed
      - Working on implementing glacial footprints into dashboard and additional work from Drew

**Drew** - In the field

### June 27, 2023

**Tim** - More adjustments to CDK for tiles storage, created new bucket
    - Continued work on logic for IFG metadata and integrating it into VRRC API, some self-training on SQL

**Mandip** - Mostly busy with NSF SAGE/GAGE Virtual Workshop (June 25-27)
       - Went through IFG bugfix comments and resubmitted PR for review.
       - Continue work on visualizing full IFG network
       - Test Tim's work on CDK for tiles storage and Chloe's latest work on glaciar footprints

**Chloe** - Continued work on implementing glacial footprints, using WMSTileLayer, it works and PR almost ready
          - Work on summary table

**Drew** - 