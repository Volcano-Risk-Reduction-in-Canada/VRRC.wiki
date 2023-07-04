# Sprint Notes

## VRRC Dashboard
- [ ] Populate Targets dropdown from API - Drew (Blocked by Beam Table)
- [ ] Add AOI overlay in Dashboard from VRRC-API - Mandip/Drew
- [ ] Internal UI design session with Melanie/Yannick - Drew 

## VRRC API
- [ ] Rework unit testing for SLC and Study table - Tim
- [ ] Implement SLC Table - Tim
    - [ ] Implement Beam Table - Tim

- [ ] Implement EODMS product upload workflow - backlogged
    - [ ] create database record
    - [ ] Download and move image product to S3

- [ ] Develop concept for storing static masks - Tim
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps

- [ ] Add DEM entry to targets table - Tim 
    - Add entry to DB diagram- Tim
    - Storing of DEM data - Tim - backlogged

## DUAP-InSAR-Processor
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
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles


## EODMS-CLI
* Note CSA processing backlog causing missed images
- [ ] Write script to populate VRRC-API SLC table when new imagery is downloaded - Drew/Tim (50%) 
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip
     - Try running on eodms-cli ec2 instance

## SAR Data Sources
- [ ] RCM MOU - Brianna? - Drew
- [ ] Task TSX StripMap over Edgecumbe - Drew


## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
      - Cloud intake form - Drew
- [ ] Cloud Formation (aws cdk) add geoserver deployment - Tim - backlogged
- [ ] Investigate Cloud Formation (aws cdk) and Kubernetes - Tim - backlogged


## Documenting & Reporting
 - [ ] ASAR - Mandip - Drew
 - [ ] Re:Invent - Tim
 - [ ] Fringe - Drew

## Fringe Paper
- [ ] First working draft 

## Demos
- Mandip - GACOS Testing
- Tim - Working Beam Table
- Drew - UI design session results

# Scrum Notes