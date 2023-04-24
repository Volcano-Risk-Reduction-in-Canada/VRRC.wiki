# Sprint Notes

## VRRC Dashboard
- [ ] add port forwarding check - Nick
- [ ] Internal design session (Sprint 7/8) - Nick, Mandip, Drew, Tim 
     * wrapped/unwrapped phase display
     * valid IFG selection
     * Time-series display
     * anything other prospective features
- [ ] Populate Targets dropdown from API (Sprint 8) - Drew

## VRRC API
- [ ] Implement SLC Table - Tim
    - Investigate EODMS SLC metadata
- [ ] Implement Beam Table
- [ ] Implement EODMS product upload workflow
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
- [ ] Create Layover and Shadow mask for each site/beam combo - Drew/Mandip
- [ ] Create all .par file processing workflow - Drew/Nick
- [ ] Gacos atm correction
      - develop workflow to apply a single atmospheric correction - Nick

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Tim/Drew


## EODMS-CLI


## SAR Data Sources
- [ ] Task TSX StripMap over Nazko - Drew
- [ ] Investigate HyP3 for S1 IFG retrieval from subscriptions (Sprint 8) - Nick/Drew


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] ANSIBLE add geoserver deployment - Tim
     - [ ] Investigate Cloud Formation and Kubernetes - Tim


## Documenting & Reporting

## Demos
- Drew - Something from Gamma - TDB
- Tim  - Upload SLC and populate metadata
- Mandip - Something from Gamma - TBD
- Nick   - Gacos ATM Correction

# Scrum Notes