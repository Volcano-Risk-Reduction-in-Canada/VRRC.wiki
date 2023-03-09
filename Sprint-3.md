# Sprint Notes

## VRRC Dashboard
- [x] Coherence matrix plot (time vs time-delta) - Nick/Drew
- [ ] Clean up Dummy Data/ update target table usage (sprint 5) - Nick
- [ ] CI/CD lint checking (sprint 4) 
- [ ] Tab between coherence/baseline plots (sprint 4) - Drew
- [x] Deprecate global variable usage - Nick
- [ ] add port forwarding check

## VRRC API
- [ ] Deploy on AWS - Tim
- [ ] Implement SLC Table - Tim
    - Investigate EODMS SLC metadata
- [x] Develop concept for storing static masks - Tim
- [ ] Populate target table (sprint 4) - 


## DUAP-InSAR-Processor
- [ ] Define Coherence Calculation Refinement - Nick/Drew/Mandip
    - [ ] Water mask? glacier mask - Mandip
    - [ ] any other manual edits - Mandip
    - [ ] Layover/shadow mask - Mandip/Drew
    - [ ] Define AOI mask as a subset, tighter to volcano hazard - Mandip
    - Consider other statistical approaches (review of literature) - backlog

- [x] Implement Baseline processing and storage workflow - Drew
- [ ] Create Layover and Shadow mask for each site/beam combo (sprint 4) - Drew
- [x] Implemented Preserve DUAP and Docker logs to S3 - Drew


## Docker-Geoserver
- implement S3 filesystem S3fs instead of EBS for Interferogram date - Drew/Tim
- explore lustre fsx/s3 implementation (sprint 5) - Tim


## EODMS-CLI


## SAR Data Sources
- [ ] Task TSX StripMap over Nazko - Drew
- [ ] Alos-4 request for all volcano sites (including Nazko) - Drew
- [ ] Define strategy for implementing S1, TSX & Alos support (sprint 4) - Drew/Nick
    - Gather prelim info
    - Doc in parent wiki

## System Architecture
- [x] AWS Pro services - Review with Charles - Drew/Nick
- [x] Investigate Dedicated AWS Environment - Tim/Drew
- [ ] ANSIBLE VRRC API deployment 50% - Tim

## Documenting & Reporting


## Demos
- Nick - Timedelta coherence plot
- Drew - s3fs
- Tim  - One command API/DB deployment
- Mandip - 

# Scrum Notes
