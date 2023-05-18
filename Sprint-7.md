# Sprint Notes

## VRRC Dashboard
- [ ] add port forwarding check - Nick Sprint-8
- [ ] Internal design session (Sprint 7/8) - Nick, Mandip, Drew, Tim 
     * wrapped/unwrapped phase display
     * valid IFG selection
     * Time-series display
     * anything other prospective features
- [ ] Populate Targets dropdown from API (Sprint 8) - Drew

## VRRC API
- [ ] Implement SLC Table - Tim - in progress
    - Investigate EODMS SLC metadata
- [ ] Implement Beam Table - backlogged
- [ ] Implement EODMS product upload workflow - backlogged
    - [ ] create database record
    - [ ] Download and move image product to S3
- [ ] Develop concept for storing static masks - Tim
    - Describe required masks - Nick/Drew/Mandip
    - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
- [ ] Add DEM entry to targets table - Tim

## DUAP-InSAR-Processor
- [x] Define Coherence Calculation Refinement - Nick/Drew/Mandip
     - [ ] Define mask sources - Mandip
- [ ] single command average coherence matrix production (backlog) - 
    - args: target, method 
- [x] Create Layover and Shadow mask for each site/beam combo - Drew/Mandip
- [x] Create all .par file processing workflow - Drew/Nick
- [ ] Gacos atm correction - Sprint 8
      - develop workflow to apply a single atmospheric correction - Nick

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Tim/Drew - Sprint 8 


## EODMS-CLI


## SAR Data Sources
- [ ] Task TSX StripMap over Nazko - Drew
- [ ] Investigate HyP3 for S1 IFG retrieval from subscriptions (Sprint 8) - Nick/Drew
      - No way to automatically download subscription Interferograms, need to write code to request processing


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation add geoserver deployment - Tim
     - [ ] Investigate Cloud Formation and Kubernetes - Tim


## Documenting & Reporting

## Demos
- Drew - Something from Gamma - TDB
- Tim  - Upload SLC and populate metadata
- Mandip - Something from Gamma - TBD
- Nick   - Gacos ATM Correction

# Scrum Notes