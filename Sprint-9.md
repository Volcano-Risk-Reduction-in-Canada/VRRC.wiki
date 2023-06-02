# Sprint Notes

## VRRC Dashboard
- [ ] Populate Targets dropdown from API - Drew
- [ ] Add AOI overlay in geoserver - Mandip/Drew

## VRRC API
- [ ] Fixes to targets table - Tim
- [ ] Implement SLC Table - Tim

- [ ] Implement Beam Table - backlogged
- [ ] Implement EODMS product upload workflow - backlogged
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
- [ ] Create all .par file processing workflow - Drew/Nick
- [ ] Gacos atm correction - Sprint 9
      - develop workflow to apply a single atmospheric correction - Nick/Mandip
- [ ] Reprocess 2-3 beam stacks to get files for atm correction analysis: Nick - backlog
      - incidence angle in map coords
      - IFG in RDC
      - DEM in RDC

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Tim/Drew - Sprint 9 


## EODMS-CLI
* Note CSA processing backlog causing missed images

## SAR Data Sources
- [ ] Task TSX StripMap over Nazko/Edgecumbe - Drew
- [x] Request to Edgecumbe RCM standard volcano coverages in July SCWG meeting - Drew
- [ ] Investigate HyP3 for S1 IFG retrieval from subscriptions (Sprint 9) - Drew/Mandip
      - (example structure) https://gitlab.seismo.nrcan.gc.ca/seismology/sentinel-tools
      - No way to automatically download subscription Interferograms, need to write code to request processing
      - write processing request and download script 


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation add geoserver deployment - Tim - backlogged
- [ ] Investigate Cloud Formation and Kubernetes - Tim - backlogged


## Documenting & Reporting

## Demos
- Drew - ???
- Mandip - HyP3 S1 
- Nick - Gacos
- Tim - Reworked targets table, SLC table functionality

# Scrum Notes