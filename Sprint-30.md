# Sprint Notes

## VRRC Dashboard
- [ ] Coherence Matrix loading latency, Profile Code - Mandip
- [ ] Observation Log UI - backlog - Drew
- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog


## VRRC API
- [ ] Implementing a observation log table 50% complete - backlog - Tim
- [ ] Add `Unrest Status` Field to `Targets` endpoint - Tim
- [ ] Change unrest status to 'unassigned' after threshold

- [ ] Populate legacy processed interferograms - backlog - Tim/Mandip
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim

## DUAP-InSAR-Processor
- [ ] CDK for running processor in Batch 80% complete - Tim
- [x] Add Interferogram Status update via VRRC-API - Tim/Drew
- [ ] Add displacement map rastertiles - new colour table required - backlog


## VRRC-InSAR-Hub 
- [x] Create Batch job in AWS to start processing - Tim
- [x] Filter EODMS downloads to only download definitive orbits - Mandip

## SSC LZA Environment
- [ ] Spin up CDK - Tim - blocked by permissions
- [x] Setup RDS Database - Tim
- [ ] Creating IAM Roles - Tim- blocked by permissions

## System Architecture
- [ ] Automate CDK deployment
    - [x] PosGreSQL
    - [x] PostGIS - manually implemented on RDS
    - [x] VRRC API 
    - [x] VRRC InSAR-Hub
    - [x] S3 Buckets
    - [x] VRRC-Dashboard
    - [ ] Batch process for Duap Insar Processor - Tim

- [ ] Optimize S3 storage classes - Tim
    - [x] Reorganize S3 files - Mandip 
    - [x] Consolidate raw data bucket everything into A4200_Volcano folders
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

## AI
- [x] Testing the COMET MODEL #1 #2 Testing/Reporting - Chloe
- [ ] Create Docker file - Chloe
- [ ] AWS Batch Infrastructure - Chloe

## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew
- [ ] Research Papers - Drew/Mandip

## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Cloud Business Requirements (CBR) update - Drew 

## RCM Orders
- Iteration 1F - submitted 
- Volcano Background Watch - Review
- Reykjanes/Kilauea - resubmit - Mandip 

## Demos
- Mandip - AWS S3 queries  
- Tim - Automated Processing with AWS Batch - InSAR hub 
- Drew - Publication Figures 

## Scrum Notes:

January 7, 2025 

January 9. 2025

January 14, 2025

January 16, 2025

January 21, 2025

January 23, 2025

January 28, 2025

January 30, 2025