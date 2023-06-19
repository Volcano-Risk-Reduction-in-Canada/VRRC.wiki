# Sprint Notes

## VRRC Dashboard
- [ ] Populate Targets dropdown from API - Drew
- [ ] Add AOI overlay in geoserver - Mandip/Drew
- [ ] Internal UI design session with Melanie/Yannick - Drew

## VRRC API
- [ ] Fixes to targets table - Tim
- [ ] Implement SLC Table - Tim
    - [ ] Implement Beam Table - Tim

- [ ] Implement EODMS product upload workflow - backlogged
    - [ ] Re: Will M. 
    - [ ] create database record
    - [ ] Download and move image product to S3

- [ ] Develop concept for storing static masks - Tim
    - Describe required masks - Nick/Drew/Mandip
    - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks

- [ ] Add DEM entry to targets table - Tim 
    - Add field - Tim
    - Storing of DEM data - Tim - backlogged

## DUAP-InSAR-Processor
- [x] Define Coherence Calculation Refinement - Nick/Drew/Mandip
     - [ ] Define mask sources - Mandip - PR pending review

- [ ] single command average coherence matrix production (backlog) - 
    - args: target, method

- [ ] Gacos atm correction - Mandip
      - develop workflow to apply a single atmospheric correction - Mandip
      - [ ] Reprocess 2-3 beam stacks to get files for atm correction analysis: Nick - backlog
          - incidence angle in map coords
          - IFG in RDC
          - DEM in RDC

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Tim/Drew


## EODMS-CLI
* Note CSA processing backlog causing missed images
- [ ] Write script to populate VRRC-API when new imagery is downloaded - Drew/Tim

## SAR Data Sources
- [ ] Task TSX StripMap over Edgecumbe - Drew
- [ ] Investigate HyP3 for S1 IFG retrieval from subscriptions - Drew/Mandip
      - { ] Fix issues with certificate error
      - [ ] Fix error with repeat login - switch to token auth
      - [ ] Commit HyP3 script to Github repo


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation add geoserver deployment - Tim - backlogged
- [ ] Investigate Cloud Formation and Kubernetes - Tim - backlogged


## Documenting & Reporting
 - [ ] Estimate travel budget for Nancy - Drew 

## Demos
- Drew/Tim -  eodms-cli POST requests to VRRC-API for new SLCs
- Mandip - Gacos
- Nick - ???

# Scrum Notes