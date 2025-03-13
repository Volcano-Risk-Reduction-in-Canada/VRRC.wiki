# Sprint Notes

## VRRC Dashboard
- [ ] Coherence Matrix loading latency, Profile Code - Mandip

- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog

## VRRC API
- [ ] Add `Unrest Status` Field to `Targets` endpoint - Tim

- [ ] Change unrest status to 'unassigned' after threshold - backlog - Tim 
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim

## DUAP-InSAR-Processor

- [ ] Add displacement map rastertiles - new colour table required - backlog


## VRRC-InSAR-Hub 

- [ ] README - Document installation instructions - Tim 


## SSC LZA Environment

- [ ] Chloe Running AI detection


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
    - [ ] Running $457.71 USD/Month as of February, 2025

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
- Mandip - ???
- Tim -  ???
- Drew - ???

## Scrum Notes:

March 11, 2025
Tim - Deployed Change to VRRC API with Unrest status field (all null) 
    - Documentation

Mandip - Working on CHIS other work
       - Securewatch - excess optical 
       - Dashboard latency issue 
       - Familiarizing with CDK
       
Drew - Final Milestone report
     - Observation Log UI

March 14, 2025
Tim - Finalizing Documentation
    - Dashboard PR Review

Drew - Dashboard PR
     - Provided access to Dashboard to Melanie and Yannick
     - Milestone Report
     - Going into the field work next week 
     - Submitting RCM orders this week Iteration 1F go for final submission
     - Abstract accepted to IAVCEI

Mandip - Review API and Dashboard PRs
       - Other CHIS work
       - Meeting with MGMT


