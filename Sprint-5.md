# Sprint Notes

## VRRC Dashboard
- [ ] Tab between coherence/baseline plots - Drew
- [ ] add port forwarding check (Sprint 6) - Nick
- [ ] Internal design session - Nick, Mandip, Drew, Tim 
     * wrapped/unwrapped phase display
     * valid IFG selection
     * Time-series display
     * anything other prospective features

## VRRC API
- [ ] Implement SLC Table - Tim
    - Investigate EODMS SLC metadata
- [ ] Populate target table - Tim
- [ ] Develop dev API/DB access strategy - Tim
- [ ] Develop concept for storing static masks (sprint 6) - Tim
    - Describe required masks - Nick/Drew/Mandip


## DUAP-InSAR-Processor
- [ ] Define Coherence Calculation Refinement - Nick/Drew/Mandip
    - [ ] Water mask? glacier mask - Mandip
    - [ ] any other manual edits - Mandip
    - [ ] Layover/shadow mask - Mandip/Drew
    - [ ] Define AOI mask as a subset, tighter to volcano hazard - Mandip
    - Consider other statistical approaches (review of literature) - backlog
- [ ] develop coherence calculation script - Mandip
    - single local coherence image to start
- [ ] single command average coherence matrix production (sprint 6) - 
    - args: target, method 

- [ ] Create Layover and Shadow mask for each site/beam combo (sprint 5) - Drew

- [ ] Gacos atm correction 
      - develop workflow to apply a single atmospheric correction - Nick

## Docker-Geoserver
- Geoserver bug crashing unexpectedly - 
    - Add 'keep alive' or restart command (docker auto re-start on failure, podman compose) - Tim/Drew
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS (sprint 6) - Tim/Drew


## EODMS-CLI


## SAR Data Sources
- [ ] RCM Standard coverage submissions - 2D
- [ ] Task TSX StripMap over Nazko - Drew
- [ ] Define workflow for implementing S1 - Drew/Nick


## System Architecture
- [ ] Investigate Dedicated AWS (Dev/Staging) Environment - Tim/Drew
- [ ] ANSIBLE add geoserver deployment - Tim

## Documenting & Reporting


## Demos
- Drew - Tabs in VRRC Dashboard
- Tim  - API Targets table
- Mandip - Coherence Calculation
- Nick   - GACOS Correction

# Scrum Notes
