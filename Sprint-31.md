# Sprint Notes

## VRRC Dashboard
- [x] Observation Log UI - Drew/Mandip
- [ ] Coherence Matrix loading latency, Profile Code - Mandip

- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog

## VRRC API
- [ ] Add `Unrest Status` Field to `Targets` endpoint - Tim
- [ ] Populate legacy processed interferograms - backlog - Tim/Mandip 19/24 complete
- [x] Update Readme docker-compose line - Tim 

- [ ] Change unrest status to 'unassigned' after threshold - backlog - Tim 
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim

## DUAP-InSAR-Processor
- [x] Run get_latest_pairs.py - Mandip 50% complete
- [ ] Add displacement map rastertiles - new colour table required - backlog


## VRRC-InSAR-Hub 
- [x] turn on auto processing trigger - Tim
- [x] Add rave notifications to insar processing queue - Tim
- [ ] Document installation instructions - Tim 
- [x] Update EODMS credentials in dev and LZA - Tim/Mandip

## SSC LZA Environment
- [x] Deploy stack with CDK - Tim - blocked by permissions
- [x] Creating IAM Roles - Tim- blocked by permissions
- [x] Populate International Volcanoes (Sites, Beams, Targets, Studies) - Drew/Chloe


## System Architecture
- [x] Automate CDK deployment 
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 
    - [x] VRRC InSAR-Hub
    - [x] S3 Buckets
    - [x] VRRC-Dashboard
    - [x] Batch process for Duap Insar Processor - Tim
    - [ ] Document deployment on LZ - Tim
    - [ ] Host 2 hr deployment training - Tim/Drew/Mandip

- [ ] Optimize S3 storage classes
    - [ ] Run Queries provided by AWS backlog

- [ ] Develop rough cost estimate for VRRC System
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
    - [ ] Running $457.31 USD/Month as of February, 2025

## AI
- [x] Testing the COMET MODEL #1 #2 Testing/Reporting - Chloe
- [ ] Create Docker file - Chloe
- [ ] AWS Batch Infrastructure - Chloe
- [ ] Investigate Synthetic IFG Generation - Chloe

## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew

## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Cloud Business Requirements (CBR) update - Drew 

## RCM Orders
- [x] Volcano Background Watch - Review - Drew
- [x] Transfer Volcano Orders from GSC to CHIS 
- [x] Edgecumbe Acquiring Downlinked orbits - Drew 

## Demos
- Mandip - 
- Tim -  Rave Notifications
- Drew - Observation UI

## Scrum Notes:

2025-02-13
Tim - Setting up daily rave notifications in vrrc-insar-hub

Mandip - Reprocessing Definitive orbits and single polarization
       - Adding get_latest_pairs.py to duap_insar_processor.py

Drew - Processing GVW backlog 
     - Writing Milestone final report
     - AWS pro serve procurement

2025-02-18
Tim - Switched on auto processing as of 2025-02-17
    - Appears to be working 
    - Integrating Rave into the InSAR hub

Mandip - Reprocessing definitive orbits
       - Harmonizing API, S3 buckets and available data in EODMS
       - Submit Edgecumbe Definitive orbits 
       - Re-ording Kilauea
       - CMOS-CGU presentation

Drew - Almost done GVW InSAR Processing
     - Still a lot of Downlinked GVW 
     - Final Report 
     - Wrangling procurement/HR 

2025-02-20
Tim - Completed Rave alert changes from InSAR Huh
    - Deploy Rave Alerts via CDK
    - Unrest status
    - Switching EODMS Credentials in AWS Secrets
    - Prerequisite for full deployment - email to document 

Mandip - Generate InSAR_Pair_list in duap_insar_processor. Connected to data_utils now
       - Reviewing Rave Alert PR
       - Downloading Edgecumbe SLCs
       - Kilauea Orders Submitted

Drew - Working Observation Log Callback Components
     - Barbarburdunga added to Volcano Watch BG
     - Finishing up Volcano watch processing in LZA
     - Paper Review CJES
     - Milestone Paper

2025-02-25
Tim - Enabled Automatic Processing with Mandip's EODMS credentials
    - PR Reviewed for Rave Alert System - merged and deployed
    - Writing Deployment Guide - CED repo branch with README

Mandip - All InSAR for Edgecumbe Complete
       - PR for All Pairs
       - Renew Kilauea Order
       - Mt Spurr 16m RD-Adhoc
       - Added Mt Spurr Site

Drew - Finished Processing GVW
     - HR Tasks 
     - Working on Observation Log UI
     - Presentation Slides x2

2025-02-27
Tim - Working on documenting deployment process
    - Documenting DB deployment
    - Document CDK deployment
    - Deploy Rave to Dev 

Mandip - Looking into VRRC dashboard latency
       - Run S1 in duap
       - Building docker vrrc containers

Drew - Milestone Final Milestone Report 
     - Working with Chloe AI detection
     - Building containers 
     - Dashboard Observation log ui