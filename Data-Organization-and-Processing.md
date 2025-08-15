## Overview

OVRO-LWA continually records data, so managing the storage and processing of that data is critical to operations. Here, we outline the organization of recorded visibility data, how it is expected to be processed, and details about lustre configuration, in order to clarify how users can go about using data for science.

The ultimate goal is for real-time pipelines to process raw data into a series of products that are suitable for science applications. Some pipelines share certain stages of processing, while others diverge from that. In that way, the flow of data can be thought of as a tree, with a single flow of raw data at the trunk and multiple pipeline products at the branches. Individual users may also do custom processing as smaller branches.

## Storage Quotas

Raw telescope data are initially managed by the "pipeline" user account and subsequently moved into specialized directories based on analysis requirements. 

**Standard User Quota:** 25 TB per user account (with some exceptions)

**Pipeline User Quota:** 150 TB for specialized pipeline accounts (notional):
- `pipeline` — Primary telescope data management and curation (see below)
- `solarpipe` — Solar observation processing (150 TB)
- `mmodepipe` — M-mode analysis pipeline (200 TB)
- `21cmpipe` — Cosmology data processing (150 TB)
- `exopipe` - Exoplanet and stellar (150 TB)
- `reasonpipe` - REASON experiment data (50 TB)

These enhanced quotas support the substantial storage requirements of pipelines for large-scale scientific analyses and a broader user groups.

## Directory Structure and Contents

### Primary Data Directories

**Initial raw locations:**
- `/lustre/pipeline/slow` — Slow visibility buffer written here by data recorders
- `/lustre/pipeline/fast` — Fast visibility buffer written here by data recorders
- `/lustre/pipeline/slow-averaged` — Optional longer visibility buffer for data averaged in frequency *currently inactive*

**Calibration and QA Data:**
- `/lustre/pipeline/calibration` — Slow visibility data saved during calibrator transits (daily) from late 2023 through 2025.
- `/lustre/pipeline/nighttime_calibration` — As above, but 5 AM calibration scans (maintained for Gregg's analysis workflows)
- `/lustre/pipeline/dynspec` — Dynamic spectrum FITS files to measure RFI (daily)

**Special visibility data:**
- `/lustre/pipeline/night-time/` — A few days in March 2024 at full resolution for m-mode analysis (excluding the averaged subfolder; see next item).
- `/lustre/pipeline/night-time/averaged` — Backlog of selected slow visibility data, averaged in frequency by a factor of 4, covering the period from late 2023 through the present (2025).
- `/lustre/pipeline/S250206dm` — Event-specific data related to LIGO gravitational wave event S250206dm
- `/lustre/pipeline/cosmology` — Full-resolution cosmology research data (>40 MHz, no frequency averaging) collected to date.

**Development:**
- `/lustre/pipeline/images_test` — Test images from real-time pipeline development and custom analysis routines
