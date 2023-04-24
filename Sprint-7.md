# Sprint Notes

## VRRC Dashboard
- [ ] add port forwarding check - Nick
- [ ] Internal design session (Sprint 7/8) - Nick, Mandip, Drew, Tim 
     * wrapped/unwrapped phase display
     * valid IFG selection
     * Time-series display
     * anything other prospective features
- [ ] Populate Targets dropdown from API (Sprint) - Drew

## VRRC API
- [ ] Implement SLC Table (sprint 7) - Tim
    - Investigate EODMS SLC metadata
- [ ] Develop concept for storing static masks (sprint 7) - Tim
    - Describe required masks - Nick/Drew/Mandip
    - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks


## DUAP-InSAR-Processor
- [x] Define Coherence Calculation Refinement - Nick/Drew/Mandip
- [ ] single command average coherence matrix production (backlog) - 
    - args: target, method 

- [ ] Create Layover and Shadow mask for each site/beam combo (sprint 7) - Drew/Mandip

- [ ] Gacos atm correction (sprint 7)
      - develop workflow to apply a single atmospheric correction - Nick

## Docker-Geoserver
- Geoserver bug crashing unexpectedly (sprint 7)
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS (sprint 7) - Tim/Drew


## EODMS-CLI
- [x] add Edgecumbe 3M36D - Drew/Mandip

## SAR Data Sources
- [x] RCM Standard coverage submissions - 2D
- [ ] Task TSX StripMap over Nazko - Drew
- [x] Define workflow for implementing S1 - Drew/Nick


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] ANSIBLE add geoserver deployment - Tim


## Documenting & Reporting
- [x] Presentation to NRCan Chief Scientist April 18, 2023

## Demos
- Drew - RCM Order Handling System
- Tim  - VRRC-API SLC Table
- Mandip - ???
- Nick   - Gacos ATM Correction?

# Scrum Notes