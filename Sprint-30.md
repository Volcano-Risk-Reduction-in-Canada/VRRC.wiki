# Sprint Notes

## VRRC Dashboard
- [ ] Observation Log UI - backlog - Drew/Mandip
- [ ] Coherence Matrix loading latency, Profile Code - Mandip
- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog

## VRRC API
- [x] Implementing a observation log table 50% complete - backlog - Tim
- [ ] Add `Unrest Status` Field to `Targets` endpoint - Tim
- [ ] Populate legacy processed interferograms - backlog - Tim/Mandip 19/24 complete
- [x] Remove unused international sites - Mandip

- [ ] Change unrest status to 'unassigned' after threshold - backlog - Tim 
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim

## DUAP-InSAR-Processor
- [ ] Run get_latest_pairs.py - Mandip 50% complete
- [ ] Add displacement map rastertiles - new colour table required - backlog


## VRRC-InSAR-Hub 
- [ ] turn on auto processing trigger - Tim
- [ ] Add rave notifications to insar processing queue - Tim

## SSC LZA Environment
- [x] Deploy stack with CDK - Tim - blocked by permissions
- [x] Creating IAM Roles - Tim- blocked by permissions
- [ ] Populate International Volcanoes (Sites, Beams, Targets, Studies) - Drew/Chloe


## System Architecture
- [x] Automate CDK deployment 
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 
    - [x] VRRC InSAR-Hub
    - [x] S3 Buckets
    - [x] VRRC-Dashboard
    - [x] Batch process for Duap Insar Processor - Tim

- [ ] Optimize S3 storage classes - Tim
    - [ ] Run Queries provided by AWS - Mandip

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
    - [ ] Running $772.00 USD/Month as of October, 2024
    - [ ] Running $862.98 USD/Month as of November, 2024
    - [ ] Running $452.04 USD/Month as of December, 2024
    - [ ] Running $496.88 USD/Month as of January, 2025

## AI
- [x] Testing the COMET MODEL #1 #2 Testing/Reporting - Chloe
- [ ] Create Docker file - Chloe
- [ ] AWS Batch Infrastructure - Chloe
- [ ] Investigate Synthetic IFG Generation - Chloe

## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew
- [ ] Research Papers IGARSS 2025 - Drew/Mandip/Tim/Chloe

## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Cloud Business Requirements (CBR) update - Drew 

## RCM Orders
- Volcano Background Watch - Review - Drew
- Transfer Volcano Orders from GSC to CHIS 
- Edgecumbe Acquiring Downlinked orbits - Drew 

## Demos
- Mandip - S3 - API Harmonization Workflow
- Tim -  API - Observation log endpoint
- Drew - IGARSS Paper Results

## Scrum Notes:

January 7, 2025 
Tim - Cleaning up cdk PRs
    - Looking into Obs log endpoint

Mandip - Organizing legacy data SLC API vs S3
       - Scripted checking for missing records
       - CDK PR Review

Drew - IAVCEIx2, IGARSS extended abstract, 
     - Fixing Issue with AI model masking

January 9. 2025

Tim - API handling for duplicate interferograms
    - Safeguards for Batch job creation
    - Observation log endpoints
    - Order SLC based on Beam ID

Drew - IGARSS Abstract Text Complete 
     - IAVCEI Abstract Text Complete 
     - CBR Forms

Mandip - Working through missing API records for SLC 
       - Blocked by BeamID additon to InSAR hub
       - Automate IFG Legacy API population via script
       - Fixing gen_insar_pairs_all.py

January 14, 2025

January 16, 2025

January 21, 2025
Tim - CDK Working with LZA
    - Still need to test deploy the dashboard
    - Working away on observation log

Mandip - Continuing data harmonization
       - CHIS Visitors Presentaton

Drew - Milestone Report
     - Looking AWS Pro Services 
     - Playing with synthetic data for 
     - Testing global in LZA 

January 23, 2025
Tim - Working on LZA vrrc-api polarization issue
    - PR for insar-hub 
    - PR for vrrc-api wrapped up in obs log PR changes
    - Obs log 50-65% complete

Mandip - Harmonizing API, S3, EODMS in vrrc-dev
       - Netherland visitors at CHIS all next week TU Delf KMMI

Drew - Writing up documentation
     - AWS budgeting for this year and next 
     - conference papers and editing other papers
     - Testing LZA environment 
     - Playing around with Synthetic InSAR Generation

February 4th, 2025
Tim - Observation log API changes - made PR
    - Additional polarization types
    - Rave Alerts for processed jobs

Mandip - Harmonizing the API and S3 buckets
       - Sorting through various sites
       - Duap insar processor fixes

February 6th, 2024
Tim - Looking at Rave alerting system implementation
    - Observation log done - Pending PR

Mandip - Working on harmonizing API, S3 buckets
       - Working on Harmonizing interferograms - 50% done 
       - Reviewing PRs x2 
       - InSAR Processing update - update all IFG pairs

Drew - Populating Global Volcano Watch in LZA
     - Working on Final Report for InSAR system 
     - Working with Chloe Research Project
     - Playing around with synthetic InSAR modelling
