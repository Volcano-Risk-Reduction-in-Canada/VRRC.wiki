# Sprint Notes

## ESA Proposal
- [ ] Literature Review

      - [x] Preliminary Review 

      - [ ] Detailed review (grouped by theme and/or research group) 
- [ ] Draft rough proposal - Drew/Mandip/Nick
- [ ] Draft rough budget - Drew/Mandip/Nick
- [ ] Draft rough schedule - Drew/Mandip/Nick
- [ ] Draft rough IT plan - Drew/Mandip/Tim
- [ ] Develop ground truth/in-situ sensor component

## VRRC Dashboard
- [ ] Add AOI overlay homepage in Dashboard from VRRC-API - Drew
- [ ] Coherence and baseline plots not updating after InSAR processing

## VRRC API
- [ ] Develop concept for storing static masks - Tim - backlogged
    - Describe required masks - Nick/Drew/Mandip
        - https://github.com/Volcano-Risk-Reduction-in-Canada/duap_insar_processor/wiki/InSAR-Masks
    - [ ] Store glacial and waterbody footprint maps
- [ ] Add DEM entry to targets table - Tim  - backlogged
    - [ ] Storing of DEM data - Tim
- [ ] Implement HyP3 processing/download for test site - Edgecumbe - Mandip - backlog
     - Try running on eodms-cli ec2 instance


## DUAP-InSAR-Processor
- [ ] single command average coherence matrix production- backlog - Mandip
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
    - [ ] Generate at all zoom levels
    - [ ] Test on Dash leaflet
    - [ ] Test on S3 directly

## Docker-Geoserver
- Geoserver bug crashing unexpectedly
    - Investigate why it's crashing - Tim/Drew/Nick
- Migrate S3 IFG storage to EFS - Drew/Tim/
    - Investigate the use of pre-cached raster tiles


## VRRC-InSAR-Hub 
- [ ] Implement EODMS product upload workflow 50%
    - [ ] create database record
    - [ ] Implement EODMS Ordering/Download
    - [ ] Download and move image product to S3
    - [ ] Create SQS job in AWS to start processing/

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
    - [ ] Medium Frequency - on hold 
    - [ ] Low Frequency    - on hold 
    - [ ] MOU 
- [ ] Draft MOU with U-Bristol Research Team/COMET

## Travel & Conference
 - [ ] ASAR Presentation TCP Deadline Aug 24 - Mandip - Drew
 - [ ] Re:Invent Nov 27th - Dec 1st - Tim

## Demos
- Mandip - RasterTiles? 
- Tim    - InSAR hub - updating SLC table with EODMS records
- Drew   - ESA Proposal - some aspect
- Nick   - ESA Proposal - some aspect


Scrum Notes:
Tim - Working InSAR hub 
    - using InSAR hub to interact with API
    - prepping for AWS trip

Mandip - Working on ESA proposal
       - added blurb about synthetic data
       - Schedule Gantt chart and WBS
       - prepping for ASAR

Drew - Working on ESA proposal
     - Meeting CSA 
     - Mila
     - Prepping presentation

Nick - Minor updates
