# Sprint Notes

## VRRC Dashboard
- [ ] add port forwarding check - Nick Sprint-9
- [x] Internal design session (Sprint 8/9) - Nick, Mandip, Drew, Tim 
      
      https://github.com/orgs/Volcano-Risk-Reduction-in-Canada/projects/1/views/1?filterQuery=repo%3A%22Volcano-Risk-Reduction-in-Canada%2FVolcanic-Interpretation-Workbench%22
- [ ] Populate Targets dropdown from API (Sprint 9) - Drew

## VRRC API
- [ ] Fixes to targets table - Tim - in progress
- [ ] Implement SLC Table - Tim - backlogged
    - Investigate EODMS SLC metadata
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
- [ ] Feature request for Duap_insar - Gamma atm correction option - backlogged


## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Tim/Drew - Sprint 9 


## EODMS-CLI


## SAR Data Sources
- [ ] Task TSX StripMap over Nazko/Edgecumbe - Drew
- [x] Request to Edgecumbe RCM standard volcano coverages in July SCWG meeting - Drew
- [ ] Investigate HyP3 for S1 IFG retrieval from subscriptions (Sprint 8/9) - Drew/Mandip
      - (example structure) https://gitlab.seismo.nrcan.gc.ca/seismology/sentinel-tools
      - No way to automatically download subscription Interferograms, need to write code to request processing
      - write processing request and download script 


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation add geoserver deployment - Tim backlogged
- [ ] Investigate Cloud Formation and Kubernetes - Tim backlogged


## Documenting & Reporting

## Demos
- Drew - par file generation and py_gamma
- Mandip - HyP3 S1 
- Nick - Gacos
- Tim - Reworked targets table, SLC table functionality

# Scrum Notes