# Sprint Notes

## VRRC Dashboard
- [ ] Coherence Matrix loading latency, Profile Code - Chloe
- [x] Site/beam change callback grabs most recent IFG from selected site/beam rather than default meager beam - Chloe
- [ ] Observation Log UI - backlog - Drew/Chloe
- [ ] Test latest dash version - backlog - Mandip
- [ ] Bilingual dashboard - backlog


## VRRC API
- [ ] Implementing a observation log table 50% complete - backlog - Tim
- [ ] Populate legacy processed interferograms - backlog - Tim 

- [ ] Add `Unrest Status` Field to `Site` endpoint - Tim
- [ ] Change unrest status to 'unassigned' after threshold
- [ ] Implement coherence matrix route - backlog - Tim 
- [ ] Implement baselines route - backlog - Tim 
- [ ] Implement potential pairs route - backlog - Tim

## DUAP-InSAR-Processor
- [x] CDK for running processor in Batch - Tim
- [x] Optimize Compute resources for DUAP-InSAR processing run - Mandip
      - c5a.2xlarge, launch templates, larger 
- [x] Add 'all pairs csv' generation workflow - Mandip/Drew

- [ ] Develop manual time-series workflow - backlog - Mandip/Drew
- [ ] Add displacement map rastertiles - new colour table required - backlog


## VRRC-InSAR-Hub 
- [ ] Create Batch job in AWS to start processing - Tim

## SSC LZA Environment
- [ ] Spin up CDK - Tim - blocked by permissions
- [x] Setup RDS Database - Tim
- [ ] Creating IAM Roles - Tim- blocked by permissions
- [ ] Setup biweekly technical meeting with Ryne - Drew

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
    - [ ] Reorganize S3 files - Mandip 
         - [ ] Consolidate raw data bucket everything into A4200_Volcano folders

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

## AI
- [ ] Testing the COMET MODEL #1 #2 Testing/Reporting - Chloe
- [ ] Create Docker file - Chloe
- [ ] AWS Batch Infrastructure - Chloe

## Documenting & Reporting
- [ ] Milestone Report due end of Fiscal - Drew
- [ ] Research Papers - Drew/Mandip

## Administrative
- [ ] Reviewing AWS ProServe proposal - in progress
- [ ] Reviewing requirements for LZA - Not urgent 
- [x] Reid/Charles meeting re:operationalization - Drew
- [x] Cloud Business Requirements (CBR) update - Drew 


## Demos
- Mandip - Optimize Compute resources 
- Chloe - AI Results / AI - Docker
- Tim - Automatic processing via Hub
- Drew - New volcano site: Mount Fentaly Global Volcano Watch

## Scrum Notes:

November 5, 2024
Tim - Deploying duap_insar_processor AWS Batch

Chloe - Running AI Detection model
      - re-running at new spatial resolution 

Drew - Reviewing 2x papers 
     - meeting with AWS s3 optimization
     - Milestone Report
     - Monthly costing 

Mandip - gen_InSAR_pairs.py script
       - add baker to the dev api
       - if time permits, I will continue with optimization of compute resources

November 7, 2024
Tim - Looking at duap_insar_processor - deploy with CDK
    - Fixing way it handles .env file 
    - Looked into LZA environment - deprioritized

Drew - Working EPSL Paper and Mosaic Paper
     - Milestone Report
     - AWS Monthly budget

Chloe - Working on AI detection 
      - Finished documentation - Kilauea/Iceland
      - Download disp wrp images scripts

Mandip - Sending daily Batch Jobs
       - Working through SSM connection blockers
       - Blocked from adding site to vrrc-api

November 12, 2024
Drew - Mostly Writing article Mt Meager, Milestone Report
     - Management Courses, security clearance
     - Administrative tasks
     - Putting together cloud budget
     - Meeting CSA Volcano watch list refresh

Chloe - Focussed on AI model 
      - Comparing output from model to displacement map
      - gdalwarp options

Mandip - continue investigating failed jobs with AWS batch and in parallel continue with optimization of compute resources. 
       - I will setup AWS via power shell, and hopefully add baker to the dev api.

November 14, 2024
Tim - CDK for Batch processor
    - Demo InSAR Hub

Mandip - Baker site setup
       - Setting up Reykjanes 5M4 with new DEM 
       - DEM processing Iceland - convert to 4326
       - Process all Reykjanes InSAR pairs

Chloe - Continuing on AI model output to InSAR displacement
      - Writing up results

Drew - Writing up Final Milestone Report
     - Writing up paper for CGS Journal (Meager)
     - AWS Budget

November 19th
Chloe - AI: building stats, looking for patterns, investigating confidence levels. 
      - Site page latency issue

Tim   - Working on automating insar processing
      - created new job and queue definitions in CDK
      - Working on changes to hub and duap-insar-processor to support automatic processing

November 21st
Tim   - New laptop: installing software, getting it setup
      - Working on changes to hub and duap-insar-processor to support automatic processing
      - Working from booth street 1 day per week

Mandip - Process all Reykjanes InSAR pairs blockers (blockers: getting some failed aws batch jobs) 
       - Working on EC2 launch template for AWS Batch due to some failed jobs
       - Optimization of compute resources

Chloe - Site page latency issue investigation
      - AI: building stats, looking for patterns, investigating confidence levels. (Blockers: waiting until all reykjanes pairs have been processed by Mandip)


November 26th
Tim   - Working on changes to to hub and duap-insar-processor to support automatic processing

Chloe - Site page latency issue investigation, might be NRCan network issues? 
      - Blockers: Waiting on Mandip for Reyjanes data to continue with AI: building stats, looking for patterns, investigating confidence levels.

Mandip - Working on generating all Reykjanes 5M4 results
       - Optimization of compute resources


November 28th
Tim   - Digging into our InSAR processor issues, investigating on how to mimic Docker environment to the WSL Ubuntu environment, 
      - Setting up WSL ubuntu environment, various issues

Chloe - Wrapping up documentation
      - Site page latency issue investigation, might be NRCan network issues? Not sure for now how to improve latency 
      - Blockers: Waiting on Mandip for Reykjanes data to continue with AI: building stats, looking for patterns, investigating confidence levels.
      - Will test DUAP locally

Mandip - Working on generating all Reykjanes 5M4 results
       - Optimization of compute resources
       - Working on various CHIS projects
       - Will test latency issues with dashboard and maybe if time permits, test DUAP locally.

December 4, 2024
Tim - Updates to duap-insar-processor - API integration

Mandip - Working on CHIS projects
       - Tested site/beam latency off NRCan network
       - Optimizing Compute Costing 
       - New EC2 launch template larger storage space
       - Re-processed all Reykjanes - less than $500

Chloe - Working on AI auto detection 
      - plotting different metrics for detection
      - Accuracy and sensitivity assessment
      - Site/Beam callback dashboard updates

Drew - Giovanni additional funds for AWS pro-serve 
     - SSC LZA Environment biweekly meetings
     - AWS S3 queries
     - Writing up - 
           - CJES Article
           - Milestone report
           - AI Conference paper (IGARSS or CSRSS) 


