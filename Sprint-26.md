# Sprint Notes

## VRRC Dashboard
- [ ] Observation Log UI - Drew/Chloe
- [x] Enhance GC Look and Feel Elements - Chloe
- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog
- [ ] Implement CI/CD - 

## VRRC API
- [ ] Implementing a observation log table - Tim
    - [ ] Define observation data model
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim 
- [ ] Populate legacy processed interferograms - backlog - Tim 


## DUAP-InSAR-Processor
- [x] Deploy to AWS Batch - Drew/Chloe
- [ ] CDK for running processor in Batch - backlog - Tim
- [x] Process backlog of rastertiles (landmass sandbox) - Mandip
        - [ ] Add displacement map rastertiles - new colour table required - backlog
- [x] Convert config.ini to .env - Chloe 
- [x] Github actions 
        - [x] Action for Docker Container build - Drew
        - [x] Flake8 and Pylint - Drew 
        - [ ] Fix Flake8 and PyLint Errors/ignore gdal_2_tiles_vrrc.py - backlog
- [ ] Check for downlinked orbits and run RCM_orb_filt.py - Mandip - Backlog
- [ ] Develop manual time-series workflow - Backlog - Mandip/Drew
- [ ] Reprocessing Reykjanes with 0 or minimal baseline optimization - Mandip


## Docker-Geoserver
- [ ] Deprecate the use of geoserver - Drew 


## VRRC-InSAR-Hub 
- [ ] Create Batch job in AWS to start processing - Tim


## SAR Data Sources
- [ ] RCM MOU - Review backlog - Drew


## System Architecture
- [ ] Dedicated AWS (Staging) Environment - backlog - Tim/Drew
- [ ] Automate CDK deployment
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 
    - [x] VRRC InSAR-Hub
    - [x] S3 Buckets
    - [x] VRRC-Dashboard
    - [ ] Batch process for Duap Insar Processor - Tim

- [ ] Optimize S3 storage classes - Tim
    - [x] Mohamed Amoura AWS Rep
    - [ ] Reorganize S3 files - Tim 
         - [ ] Consolidate raw data bucket everything into A4200_Volcano folders
         - [ ] Migrate raster tiles from vrrc-insar-store-dev to vrrc-insar-tiles-store-dev


- [ ] Develop rough cost estimate for API and DB - Tim
    - [ ] Running $140 USD/month as of Jan 29, 2024 
    - [ ] Running $106 USD/month as of Feb 26, 2024 
    - [ ] Running $145 USD/month as of March 18, 2024
    - [ ] Running $154.67 USD/month as of April , 2024
    - [ ] Running $209.46 USD/month as of May , 2024
    - [ ] Running $248.00 USD/month as of June , 2024
    - [ ] Running $288.00 USD/month as of July , 2024
    - [ ] Running $354.17 USD/Month as of August, 2024
    - [ ] Running $437.00 USD/Month as of September, 2024


## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew/Nick 


## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Reviewing requirements for LZA - 
- [x] Start engagement with SSC Science Cloud Enablement
- [ ] Request access to AWS LZA environment - Drew/Tim

- [ ] Reach out to Hugo Drouin re: EODMS VAP API - backlog


## Demos
- Mandip - 
- Chloe - Dashboard updates
- Tim - S3 costs or API side of observation log
- Drew - AWS batch

## Scrum Notes:
2024-09-05
Tim - Working on S3 bucket optimization/lifecycle policies
    - Away until Wed Sept-11

Mandip - Added new sites to stack 
       - After Friday, away until Oct 1

Chloe - Continuing duap_insar_processor
      - ECR uploading working
      - Working on getting batch working
      - Observation Log UI data model diagram

Drew - AWS Batch running

2024-09-12
* Tim - Working on S3 CDK config - bringing tiles bucket under CDK management and configuring lifecycle policies
* Chloe - Working on dashboard UI, implementing observation log. Also monitoring AWS costs and posting costs daily in Slack.

2024-09-17
* Tim - Testing out life cycle policies, deploying policies via CDK. Starting work on observation log API.
* Chloe - Finishing up observation log UI, other misc improvements to Workbench (such as clicking top-left logo to navigate to homepage)

2024-09-19
* Tim - Implemented User table, continuing to build out API logic for observations and users
* Chloe - Done observation log and redesign UI - working through PEP8 errors 
 
2024-09-24
* Tim - Observation Log API, pytest-testing
      - playing around with S3 lifecycle policies
      - Testing bucket policy application in CDK

* Drew - Getting back from holidays - email backlog
       - SSC Cloud Science Enablement Team 
       - IGARSS Abstracts 
       - Dashboard PR Review

* Chloe - Workbench re-design 
        - Observation log UI complete
        - Changes to overview page summary table

2024-01-10
* Chloe - PR for duap-insar-processor
        - Fixing pep errors linting errors
        - PR for dashboard

* Drew - 1-pager Giovanni at DRDC 
       - Follow up with AWS 



