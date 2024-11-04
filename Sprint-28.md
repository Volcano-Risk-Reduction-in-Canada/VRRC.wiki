# Sprint Notes

## VRRC Dashboard
- [ ] Observation Log UI - backlog - Drew/Chloe
- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog


## VRRC API
- [ ] Implementing a observation log table 50% complete - backlog - Tim
    - [x] Define observation data model -Tim /Chloe
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim 
- [ ] Populate legacy processed interferograms - backlog - Tim 
- [x] Improvements to interferograms GET requests - Tim
- [ ] Add `Status` Field to `Site` endpoint - Tim
- [ ] Change status to 'unassigned' after threshold

## DUAP-InSAR-Processor
- [ ] CDK for running processor in Batch - backlog - Tim
- [ ] Add displacement map rastertiles - new colour table required - backlog
- [x] relocate rastertiles to correct s3 bucket - Mandip
- [ ] Develop manual time-series workflow - Mandip/Drew
- [x] Reprocessing Reykjanes with 0 or minimal baseline optimization - Mandip/Drew
- [ ] Optimize Compute resources for DUAP-InSAR processing run - Mandip
- [ ] Check for downlinked orbits and run RCM_orb_filt.py - Backlog - Mandip

## VRRC-InSAR-Hub 
- [ ] Create Batch job in AWS to start processing - Tim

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

- [ ] Deploying environment to new SSC LZA environment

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



## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew 
- [x] 1-pager for vrrc review - Mandip/Chloe

## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Reviewing requirements for LZA - Not urgent 
- [x] Kickoff engagement with SSC Science Cloud Enablement
- [x] Request access to AWS LZA environment - Drew/Tim
- [ ] Reid/Charles meeting re:operationalization 
- [ ] Cloud Business Requirements (CBR) update - Drew 


## Demos
- Mandip - 
- Chloe - 
- Tim -
- Drew - 

## Scrum Notes:

