# Sprint Notes

## VRRC Dashboard
- [ ] Populate Targets dropdown from API - Drew
- [ ] Add AOI overlay homepage in Dashboard from VRRC-API - Drew
- [ ] Internal UI design session convert meeting notes to github issues - Drew 
      - [ ] Consider additional Dash development resource (Student/TBIPS/Casual) - Drew

## VRRC API
- [ ] Implement SLC Table - Tim
    - [ ] Implement Beam Table - Tim

- [ ] Implement EODMS product upload workflow
    - [ ] create database record
    - [ ] Download and move image product to S3
    - [ ] Create SQS job in AWS to start processing

- [ ] Develop concept for storing static masks - Tim
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps

- [ ] Add DEM entry to targets table - Tim 
    - [ ] Storing of DEM data - Tim - backlogged

- [ ] Implement HyP3 processing/download - Mandip, Tim, Drew

## DUAP-InSAR-Processor
- [ ] single command average coherence matrix production (backlog) - 
    - args: target, method

- [ ] Gacos atm correction - Mandip
      - develop workflow to apply a single atmospheric correction - Mandip
      - [ ] Reprocess 2-3 beam stacks to get files for atm correction analysis: Nick - backlog
          - incidence angle in map coords
          - IFG in RDC
          - DEM in RDC
       - Open conversation with Gacos Dev team

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles


## EODMS-CLI
- [ ] Write script to populate VRRC-API SLC table when new imagery is downloaded - backlog - Drew/Tim (50%) 
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance

## SAR Data Sources
- [ ] RCM MOU - Brianna - Drew
- [ ] Task TSX StripMap over Edgecumbe - Drew


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation (aws cdk) add geoserver deployment - Tim - backlogged
- [ ] Investigate Cloud Formation (aws cdk) and Kubernetes - Tim - backlogged


## Documenting & Reporting

## Travel & Conference
 - [ ] ASAR Presentation TCP Deadline Aug 24 - Mandip - Drew
 - [ ] Re:Invent - Tim
 - [ ] Fringe - Drew


## Demos
- Mandip - Atmospheric corrections using Gacos vs atm_mod2/atm_mod_2d vs Raider
- Tim - VRRC-API Beam Table/SLC table
- Drew - VRRC Dashbboard Home page
- Nick - 5 Mins on PCA of time-series

# Scrum Notes