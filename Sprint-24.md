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

- [ ] Formalize duap-insar-processor DevOps - Tim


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
Drew - 

## Scrum Notes:
