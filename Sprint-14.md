# Sprint Notes

## VRRC Dashboard
- [ ] Add AOI overlay homepage in Dashboard from VRRC-API - Drew

## VRRC API
- [ ] Rework link between SLC and target table - Tim
- [ ] Develop concept for storing static masks - Tim - backlogged
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps

- [ ] Add DEM entry to targets table - Tim  - backlogged
    - [ ] Storing of DEM data - Tim

- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance


## DUAP-InSAR-Processor
- [ ] single command average coherence matrix production  - Mandip
    - args: target, method

- [ ] Gacos atm correction - Mandip - On Pause
      - develop workflow to apply a single atmospheric correction - Mandip
      - [ ] Reprocess 2-3 beam stacks to get files for atm correction analysis: Nick - backlog
          - incidence angle in map coords
          - IFG in RDC
          - DEM in RDC
       - Open conversation with Gacos Dev team

- [ ] RAiDER Atmospheric Correction - Mandip
    - [x] Investigate use - Mandip
    - [ ] Generate test correction - Mandip
    - [ ] Document Weather model requirements - Mandip
        - [ ] ECMWF Costs
        - [ ] Access to Environment Canada weather model - Nick

- [ ] Raster Tiles - Mandip
    - [x] auto create RGB Geotiff
    - [x] create raster tiles (gdal2tiles.py)
    - [ ] Test on Dash leaflet
    - [ ] Test on S3 directly

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles


## VRRC-InSAR-Hub 
- [ ] Implement EODMS product upload workflow 50%
    - [x] Finish implementing EODMS search
    - [ ] Implement EODMS Ordering/Download
    - [ ] create database record
    - [ ] Download and move image product to S3
    - [ ] Create SQS job in AWS to start processing

## SAR Data Sources
- [ ] RCM MOU - Brianna - Drew

## System Architecture
- [ ] Dedicated AWS (Dev/Staging) Environment - Tim/Drew
- [ ] Cloud Formation (aws cdk) add geoserver deployment - Tim - backlogged
- [ ] Investigate Cloud Formation (aws cdk) and Kubernetes - Tim - backlogged


## Documenting & Reporting

## Administrative
- [ ] Defining Global Volcano watch shapefile for CSA
    - [x] High Frequency   - 
    - [ ] Medium Frequency - 
    - [ ] Low Frequency    - 
    - [ ] MOU 
- [ ] Draft MOU with U-Bristol Research Team/COMET

## Travel & Conference
 - [ ] ASAR Presentation TCP Deadline Aug 24 - Mandip - Drew
 - [ ] Re:Invent Nov 27th - Dec 1st - Tim


## Demos
- Mandip - RAiDER
- Tim - EODMS Search with VRRC-InSAR-Hub
- Drew - Campi Flegrei results

# Scrum Notes:
Tim - Going through AWS re:invent session registration
    - EODMS Search Working in InSAR hub

Mandip - Rastertiles, fixing zoom issue
       - Continue setting up EC2 instance
       - RAiDER if time permits

Drew - Campi Flegrei 5M18, process full stack
     - Looking how we can plug into G-VEWERS
     - 

2023-10-19
Tim - EODMS Search 
    - Testing EODMS ordering
    - Getting travel sorted

Drew - Dashboard error handling when no response from API
     - DeepLearning model failed on Campi Flegrei - investigating why
     - ASAR Abstract accepted

Mandip - Fixing up raster tiles
       - Dash leaflet