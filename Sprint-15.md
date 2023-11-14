# Sprint Notes

## ESA Proposal
- [x] Literature Review
- [x] Review potential AI Collaborators (Minerva, MILA, MDA, others?) - Drew/Mandip/Melanie/Nick
- [ ] Draft rough proposal - Drew/Mandip
- [ ] Draft rough budget - Drew/Mandip
- [ ] Draft rough schedule - Drew/Mandip
- [ ] Draft rough IT plan - Drew/Mandip/Tim
- [x] Draft rough scientific concept (Automated Fringe detection, automated/optimized source modelling, maybe some kind of Sentinel-1 tip and queue) - Drew/Mandip/Nick


## VRRC Dashboard
- [ ] Add AOI overlay homepage in Dashboard from VRRC-API - Drew

## VRRC API
- [x] Rework link between SLC and target table - Tim
- [x] Adding special handling flag to SLC table - Tim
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
- Mandip - rastertiles v2
- Tim -    eodms ordering/downloading
- Drew -   Bid draft update

# Scrum Notes:
October 31, 
Tim - VRRC API changes
    - working on hub

Mandip - New HyP3 scene over Campi_Flegrei
       - blockers: osgeo, dependencies
       - pumpkin carving
       - lit review - scientific concept

Drew - Emailed CSA, Re: data sharing
     - Compiling Scientific concept for ESA proposal
     - Following up on Lit review

November 2, 2023:
Tim - merged changes to VRRC API
    - working on InSAR Hub now
         - downloading imagery and updating metadata

Drew - Working ESA proposal
     - Getting Edgecumbe, Campi Flegrei and Vesuvius

Nov 7 - 
Tim - VRRC-API working on SLC table, adding specialhandling flag

Nick - Busy working on other stuff, plugging in later this week

Mandip - in-person attendance to ASAR
       - ESA lit review
           - Reviewing tip & queue methodologies
           - Deep Learning approach

Drew - Reaching out the Mila director
     - VRRC dev environment
     - Working on ASAR presentation
     - Working on ESA proposal
     - USGS Edgecumbe RCM data