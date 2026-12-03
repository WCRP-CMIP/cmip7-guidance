---
layout: default
title: CMIP7 Participation Guidance for Modellers
---

# CMIP7 Participation Guidance for Modellers


## 1. Requirements & Expectations

Groups who plan to participate in CMIP7 should (in roughly this order, although model documentation should be 
provided as early as possible):

* Inform the CMIP IPO of your intention to participate, and confirm to the IPO your key modelling centre contacts. Without completing this step, you will not receive key modelling centre communications.

* Indicate your intention to participate by [registering your institution and model](cv_registration.md) with the 
  [CMIP7 Controlled Vocabularies](https://github.com/WCRP-CMIP/CMIP7-CVs). 
  Publication of your model output (on ESGF) will not be possible
  without first registering your institution and model, which includes providing the
  **Essential Model Documentation (EMD)** for your model. 
  The EMD registration process is [documented here](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/). 
  The institution registration process is [available here](cv_registration.md#21-institution-registration) (including the list of institutes that are already registered).

* **Output grids for regridded data must also be registered** via the same online form used to describe the native computational grids, as described in the [EMD documenation](https://emd.wcrp-cmip.org/docs/Information_for_Submitters/Submission-Guide/) (i.e., for any grid used to report data that is not the model's native computational grid). It is recommended to do this at the same time as creation of the general EMD documentation (rather than afterwards), and remember that grid(s) for all archived variables must have been described prior to data publication, so that their grid labels (e.g. `g###`) can be included in the file metadata and file names. 
  
  !!! tip "EMD Tools"
      - **View your registered model**: [EMD Model Documentation](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/Model/)
      - **Track submission progress**: [Progress Tracker](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/Progress_Tracker.html) (enter your GitHub ID)

[//]: # (* Following, or as part of, the registration of your models you will be able to indicate your )
[//]: # (  intention to participate in community MIPs through the `activity_participation` information )
[//]: # (  for your models. Information on community MIPs can be found [here](https://wcrp-cmip.org/mips). )

* Ensure that you have joined the modelling group mailing list -- if unsure please 
  contact the [CMIP IPO](mailto:cmip-ipo@esa.int) for further details.

* Perform required DECK and MIP experiments, using the required 
  [experiment set up and associated forcing datasets](./Experiment_set_up_and_Forcings/index.md).

* Save all requested model output as specified in the 
  [Data Request](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/) where possible (see section 4 below).
  Prioritise the [Baseline Climate Variables](https://gmd.copernicus.org/articles/18/2639/2025/), a group of 131 variables that are requested from all experiments (the "Core" Data Request).

* Document all simulations including forcing information and a description of ensemble variants
  (details to be clarified later,
  discussion of how to capture forcing information [here](https://github.com/PCMDI/input4MIPs_CVs/issues/415)).

* Prepare and make available model output according to CMIP7 specifications
  (see sections 
  [5](#5-model-output-requirements),
  [6](#6-software-for-preparing-output),
  and [7](#7-software-for-checking-output)
  below).

* Plans for dataset DOI registration and data citation facilities are under consideration and 
  further information will be provided in due course.

* Correct published data when errors are discovered. Errors should be documented using the
  [ESGF Errata Service][errata-service] before further action is taken, e.g. retraction
  and publication of replacement datasets.  Please note that the Errata Service supports 
  [user proposed issues](https://ipsl.gitbook.io/esgf-errata-service/errata-service-web-pages/propose-an-issue-through-webforms),
  which are moderated and passed to modelling groups as required. Further information about the
  service is available in the 
  [Errata Service Documentation](https://ipsl.gitbook.io/esgf-errata-service).


!!! info "Data production overview:"
    Key steps for data preparation and publication readiness are outlined in the slides from [CMIP 2026 workshop WIP session](https://zenodo.org/records/18934629) (slides 30-36).


## 2.  Experiment Design

The CMIP7 protocol and experiments are described in a [special issue of Geoscientific Model Development](https://gmd.copernicus.org/articles/special_issue1315.html) with an overview 
of the overall design and scientific strategy provided in the lead article of that issue by 
[Dunne et al. (2025)]( https://doi.org/10.5194/gmd-18-6671-2025).

<!-- 'required' rather than 'encouraged' ? I thought DECK was entry ticket to being able to do anything... -->
-	Each model participating in CMIP7 is encouraged to contribute results from the eight DECK experiments 
  (`amip`, `piControl`/`esm-piControl`, `abrupt-4xCO2`, `1pctCO2`, `historical`/`esm-hist`, `piClim-control`, `piClim-anthro`, 
  `piClim-4xCO2`).
  The experiment set up for each simulation can be found in [experiment set up and forcings](./Experiment_set_up_and_Forcings/index.md).
  The simulation protocols were published in [Dunne et al. (2025)](https://doi.org/10.5194/gmd-18-6671-2025)
  (but modelling teams are encouraged to use these pages as the source of truth in case errors have been discovered since publication,
  if there is any confusion please raise an issue at <https://github.com/WCRP-CMIP/cmip7-guidance/issues/new>).
  These experiments are considered to baseline the climate models and are directly overseen by the CMIP panel. 
  With the introduction of emission driven simulations, where relevant,
  the panel now allows models to complete the DECK simulations in emission driven or concentration driven simulations.
-	In addition to the DECK, each modelling group is encouraged to complete the Assessment Fast Track experiments described in 
  [Dunne et al. (2025)](https://doi.org/10.5194/gmd-18-6671-2025) <!-- TODO: double check against esgvoc names -->
  (`esm-scen7-h-AQ`, `esm-scen7-h-Aer`, `esm-scen7-vl-AQ`, `esm-scen7-vl-Aer`, `hist-piAQ`, `hist-piAer`,
  `piClim-CH4`, `piClim-N2O`, `piClim-NOx`, `piClim-ODS`, `piClim-SO2`,
  `1pctCO2-bgc`, `1pctCO2-rad`, `esm-flat10`, `esm-flat10-cdr`, `esm-flat10-zec`,
  `amip-p4k`, `amip-piForcing`, `abrupt-2xCO2`, `abrupt-0p5xCO2`,
  `hist-aer`, `hist-GHG`, `hist-nat`, `dcppB-forecast-cmip6`, `g7-1p5K-sai`, `land-hist`,
  `abrupt-127k`, `piClim-aer`, `piClim-histaer`, `piClim-histall`,
  `scen7-vl`/`esm-scen7-vl`, `scen7-vl-ext`/`esm-scen7-vl-ext`,
  `scen7-ln`/`esm-scen7-ln`, `scen7-ln-ext`/`esm-scen7-ln-ext`,
  `scen7-l`/`esm-scen7-l`, `scen7-l-ext`/`esm-scen7-l-ext`,
  `scen7-ml`/`esm-scen7-ml`, `scen7-ml-ext`/`esm-scen7-ml-ext`,
  `scen7-m`/`esm-scen7-m`, `scen7-m-ext`/`esm-scen7-m-ext`,
  `scen7-hl`/`esm-scen7-hl`, `scen7-hl-ext`/`esm-scen7-hl-ext`,
  `scen7-h`/`esm-scen7-h`, `scen7-h-ext`/`esm-scen7-h-ext`,
  ).
  As above, the experiment set up for each simulation can be found in [experiment set up and forcings](./Experiment_set_up_and_Forcings/index.md)
  and modelling teams are encouraged to use these pages as the source of truth in case errors have been discovered since publication.

## 3.  Forcing data sets

The forcings to be used for each experiment can be found at [experiment set up and forcings](./Experiment_set_up_and_Forcings/index.md).

## 4.  Model output fields (data request)

The [CMIP7 Data Request](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/) specifies the list of model output variables that should be saved from each of the CMIP7 experiments. 
Find the [latest Data Request release here](https://wcrp-cmip.org/cmip7-data-request-latest).

The Data Request is organized into **Opportunities** describing scientific goals and the model output needed to achieve them. 
These Opportunities were developed through a wide community consultation, leading to a Data Request structured into three overarching parts: **Core**, **Harmonised**, and **Unharmonised**.

!!! note "Changes since CMIP6"

    Key new features of the CMIP7 Data Request include:

    - Use of **Opportunities** to document scientific objectives linked to variables and experiments
    - The three-part structure, with **Core** denoting a relatively small number of highest-priority variables
    - Access via the online [Airtable interface](https://bit.ly/CMIP7-DReq-latest), [web viewer](https://cmip-data-request.github.io/cmip7-dreq-webview/latest), and a [python API](https://github.com/CMIP-Data-Request/CMIP7_DReq_software) for programmatic use

    These features are explained in more detail below.

### Core request

This component of the CMIP7 Data Request comprises a core list of 131 variables that are **requested from all experiments**. 
These model output variables, referred to as **Baseline Climate Variables for Earth System Modelling** (ESM-BCVs), enable evaluation of climate simulations across CMIP phases and MIP experiments. 

The development of the first version of the ESM-BCVs list, which segued into the wider public consultation process that developed the CMIP7 Data Request, is described in [Juckes et al. (2025)](https://doi.org/10.5194/gmd-18-2639-2025).
To promote their consistent availability across the ESGF archive, modellers are requested to provide these variables with highest priority, from every experiment.
The **Priority Level** of these variables is denoted as **Core**.

### Harmonised request

The Harmonised component of the CMIP7 Data Request is organized into 46 **Opportunities** that are grouped by five scientific **themes**: Atmosphere, Earth System, Impacts & Adaptation, Land & Land-ice, and Ocean & Sea-ice.
Five **thematic papers** in the [CMIP7 GMD Special Issue](https://gmd.copernicus.org/articles/special_issue1315.html) give an overview of the scientific rationale and requested variables for each theme's Opportunities.

Each **Opportunity** in the Data Request database specifies:

- A description of its scientific topic, justification of resources, and expected scientific impacts;
- The experiments from which output is requested (organized into **Experiment Groups**);
- The variables requested from those experiments (organized into **Variable Groups**).

The ESM-BCVs are represent as an Opportunity that requests output from *all* experiments, with its Variable Groups having a **Priority Level** of **Core** (interpreted as higher than other three priority levels).
All other Variable Groups are assigned a priority of **High**, **Medium**, or **Low**:

- **High**: The variables support the core objectives of the Opportunity, and are required to make it viable.
- **Medium**: These variables deliver extra information enabling analysts push the scientific boundaries further.
- **Low**: These variables help to fill gaps and are more speculative. This priority level can also be used for data that has prior agreement to be produced by particular modelling centres, so it is not expected by additional centres unless they wish to participate.

Opportunities document why variables are requested and provide modellers the flexibility to support community-driven scientific questions aligning with their own goals.
Based on a set of Opportunities supported, the [Data Request Software](https://github.com/CMIP-Data-Request/CMIP7_DReq_software) produces lists of requested variables for each experiment (see [Tools](#tools-to-access-and-use-the-data-request), below).
Modellers preferring not to customize their data production via Opportunity selection may simply choose to support *all* Opportunities.


<!-- The Harmonised component has been developed to meet AR7 deadlines and is targeted primarily at the AFT experiments, but also includes experiments outside the AFT. -->

### Unharmonised request

This component will be driven by community MIPs, with high flexibility, following the initial phase of CMIP7 production focusing on the AR7 AFT experiments.
Development of the Unharmonised component is in progress, with guidance to follow. 
It is likely to involve MIP-defined Opportunities defining their requests subject only to transparent technical requirements.

### Tools to access and use the Data Request

The [CMIP7 Data Request](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/) webpage provides links to the [latest version of the Data Request](https://wcrp-cmip.org/cmip7-data-request-latest), which can be [viewed online](https://bit.ly/CMIP7-DReq-latest) in the cloud-based **Airtable** application. User guidance on accessing the Data Request via Airtable is provided. 
An HTML-based Github-hosted view of the latest Data Request version is also [available here](https://cmip-data-request.github.io/cmip7-dreq-webview/latest/index.html).

The [Data Request Software](https://github.com/CMIP-Data-Request/CMIP7_DReq_software) provides a **python API** and scripts that can be used to query the data request and incorporate it into modelling workflows. 
Given a list of Opportunities supported, the software will determine the resulting lists of variables to output from each experiment by combining the separate requests from each Opportunity.



## 5.  Model output requirements

CMIP7 model output requirements are similar to those in CMIP6, with notable changes including:

- Updated [Global Attributes and Data Reference Syntax (DRS)](./Global_Attributes.md)
- Introduction of [Branded Variable Names](./Branded_Variables.md) used in output filenames, directory paths, and [CMOR tables](https://github.com/WCRP-CMIP/cmip7-cmor-tables/)
- Information on the [Data Request](#4-model-output-fields-data-request) is available via several entry points: [Airtable database](https://bit.ly/CMIP7-DReq-latest), [web viewer](https://cmip-data-request.github.io/cmip7-dreq-webview/latest), and [python API](https://github.com/CMIP-Data-Request/CMIP7_DReq_software)

As in CMIP6, all CMIP7 output will be stored in netCDF files with one variable stored per file.
The requested output fields can be determined [from the Data Request as described above](#4-model-output-fields-data-request).
As in CMIP6, the data must be “CMORized” (i.e., written in conformance with all the CMIP standards). 
The CMIP standards build on the [CF-conventions](https://cfconventions.org/), which define metadata that provide a description of the variables and their spatial and temporal properties. 
This facilitates analysis of the data by users who can read and interpret data from all models in the same way.

!!! warning "Quality Control of netCDF files"

    [Publication to ESGF](./Guidance_for_ESGF.md) requires CMORized netCDF files to pass Quality Control (QC) checks.
    More information on the **ESGF Quality Control (QC) Framework** [is here](#7-software-for-checking-output).

As [described below](#6-software-for-preparing-output) it is recommended, but not required, that the CMOR software library be used to rewrite model output in conformance with the standards.
Data requirements are defined and discussed in the following documents:

- [Definition of CMIP7 netCDF Global Attributes][global-attributes-latest], which includes specifications for file names and directory structures
- [Reference "controlled vocabularies" (CVs) for CMIP7](https://github.com/WCRP-CMIP/CMIP7-CVs)
- [Guidance on output grids][grids-guidance-latest]
- Requested atmospheric pressure levels are described in [Table 2 / Figure 2 of Dingley et al. 2025](https://egusphere.copernicus.org/preprints/2025/egusphere-2025-3189/)
- [Guidance on time averaging (with masking)](../CMIP6/time_and_area_averaging.md) (CMIP6 guidance, to be reviewed).

Additional metadata requirements are imposed on a variable by variable basis as specified in the Data Request.
Many of these are recognized by CMOR (through input via the CMIP7 CMOR Tables), which will ensure compliance.
In addition to standardized metadata (e.g., cell methods) provided in the Data Request (and CMOR tables) for each requested variable, data producers should be aware that important information may be given in the **Processing Note** and **Description** of a requested variable.
These may be viewed in the Data Request [using Airtable](https://bit.ly/CMIP7-DReq-latest) ("Variables" tab, 3rd from left) or in the [web viewer](https://cmip-data-request.github.io/cmip7-dreq-webview/latest/variables.html).

Data producers should note that Controlled Vocabularies (CVs) play a key role in ensuring uniformity in the description of datasets across all models.
CVs are relied on in constructing file names and directory structures, and enable faceted searches of the CMIP7 ESGF archive. 
CMIP7 output requirements that are critical for successful ingestion and access via ESGF [will be enforced](#7-software-for-checking-output) when publication of the data is initiated.
The success of CMIP7 also depends on making sure that even the requirements that cannot be checked by ESGF are met. 
This is the responsibility of all data producers preparing model output for CMIP7.
**Non-compliant could potentially be removed from ESGF search indices**.

An additional requirement, that was not present in CMIP6, is the need to ensure that all model output files published to ESGF must have a cloud-optimised internal file structure that allows for efficient remote access to the files (i.e. accessing the data directly from the archive _without_ downloading a local copy).
The cloud-optimisation of a netCDF file has no impact on the actual values of the file's attributes or data, but relates to data array "chunk" sizes, as well as other internal file structure (sometimes referred to as "B-trees").

All CMIP7 datasets must be structured with the following features (in summary), which are necessary for efficient remote access:

- The time coordinate and time bounds variables, if they exist, each have a single data chunk.

- The data variable has data chunks that are at least 4 mebibytes in size.

- All of the internal file metadata are collated to a contiguous block at the start of the file.

As [described below](#6-software-for-preparing-output), it is recommended, but not required, that the `cmip7repack` software library be used to rewrite model output in conformance with these internal file structure requirements.
There is also a `check_cmip7_packing` software library that can be used to check if a file is compliant, and this tool will be used as part of the [ESGF Quality Control (QC) Framework](#7-software-for-checking-output).


## 6.  Software for preparing output

While CMOR is widely used for preparing standardised model output for CMIP and other projects, other tools are available.
Developers of tools that do an equivalent job to CMOR for CMIP7 are invited to 
[raise an issue](https://github.com/WCRP-CMIP/cmip7-guidance/issues/new) on github and ideally provide a PR with an 
update to this section of the documentation.

### 6a CMOR

CMOR, the `Climate Model Output Rewriter`, is a library written in C with interfaces for both Fortran and Python, with the aim of enforcing correct data and metadata structures for projects such as CMIP, which are now used widely across many projects.
CMOR is maintained by PCMDI on [github](https://github.com/PCMDI/cmor) and has documentation [here](https://cmor.llnl.gov/).
It is available for installation via [conda](https://anaconda.org/conda-forge/cmor), and via pip since version 3.15.0 using the wheel builds provided on the [release page](https://github.com/PCMDI/cmor/releases/latest).
For CMIP7, the CMOR library has been updated in line with the changes to the [CMIP7 Global Attributes][global-attributes-latest]. 
The **minimum CMOR version** recommended for CMIP7 production is [CMOR 3.15.1](https://github.com/PCMDI/cmor/releases/3.15.1).

The CMOR PrePARE tool, used for quality checking in CMIP6, has been retired and data producers should refer to the [Quality Control (QC) checks section](#7-software-for-checking-output) below for guidance on its replacement.

CMOR uses three main inputs;

| Input component | Description | 
| --- | --- |
| `CMOR tables`| JSON files describing the variables (metadata attributes for variables) |
| `Controlled Vocabulary`| A JSON file describing the allowed values of metadata fields |
| The `Input JSON file` | control information and specific values of metadata (global attributes) to be used in the creation of output files |

For CMIP7 the [CMOR tables](https://github.com/WCRP-CMIP/cmip7-cmor-tables/) have been constructed from 
the [CMIP7 data request](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/) and releases of these tables, starting with version v1.2.2.2, will follow data request releases until the new WCRP Variable Registry is established.
Note that CMOR tables may also be referred to in some contexts as MIP tables.

The Controlled Vocabulary (CV) JSON file used by CMOR is [available here](https://github.com/WCRP-CMIP/cmip7-cmor-tables/blob/main/tables-cvs/cmor-cvs.json).
This file is updated automatically when [new CVs entries are registered](cv_registration.md).
For easier viewing the same information is also provided in [files separated by CV term](https://github.com/WCRP-CMIP/cmip7-cmor-tables/tree/main/tables-cvs/split-view).
Users should be aware that the primary source of CMIP7 CVs information is [esgvoc](https://esgf.github.io/esgf-vocab/), from which information required by CMOR propagates into the CV JSON file used by CMOR.

Examples of the input JSON file for CMOR are available via [a jupyter notebook](https://github.com/WCRP-CMIP/cmip7-cmor-tables/blob/main/cmor_demo.ipynb).

### 6b cmip7repack

`cmip7repack`, for repacking CMIP7 datasets to have a cloud-optimized internal structure, is a command-line tool maintained by NCAS on [github](https://github.com/NCAS-CMS/cmip7repack), will be available for installation via [conda](https://anaconda.org/conda-forge/cmip7repack), and has documentation [here](https://github.com/NCAS-CMS/cmip7repack).

`cmip7repack` is easy to use, taking a list of CMIP7 datasets as inputs and writing out new cloud-optimised files, _for which all attributes and data values are unchanged_. This should be the last file-processing step prior to publication to ESGF, because further processing steps, such as CMORization, could change the internal file structure in a non-optimal manner.

For example, to repack a number of netCDF datasets, creating new files with the file name suffix "_cmip7repack":

```
$ cmip7repack *.nc
```

It can also be configured to overwrite the original files:

```
$ cmip7repack -o *.nc
```

There are also other configuration options that may be useful in adapting this tool to your workflow:

```
$ cmip7repack
USAGE: cmip7repack [-d size] [-h] [-o] [-v] [-V] [-x] [-z n] FILE [FILE ...]
Full man page with -h
```

`check_cmip7_packing`, for checking whether or not CMIP7 datasets have an acceptable cloud-optimized internal structure, is a command-line tool maintained by NCAS on [github](https://github.com/NCAS-CMS/cmip7repack), will be available for installation via [conda](https://anaconda.org/conda-forge/cmip7repack), and has documentation [here](https://github.com/NCAS-CMS/cmip7repack).

`check_cmip7_packing` is easy to use, taking a list of CMIP7 datasets as inputs and checking each one for compliance, reporting on the reasons of non-compliance for any files which fail the checks.

For example, to check a number of netCDF datasets:

```
$ check_cmip7_packing *.nc
```

There are also configuration options that may be useful in adapting this tool to your workflow:

```
$ check_cmip7_packing
usage: check_cmip7_packing [-h] [-v] [-V] FILE [FILE ...]
Full man page with -h
```



## 7. Software for checking output

The **ESGF Quality Control (QC) solution** is built around a new plugin developed for the [IOOS Compliance Checker](http://ioos.github.io/compliance-checker/), providing a unified and extensible way to validate climate model outputs intended for publication on the Earth System Grid Federation (ESGF). 
Documentation for the WCRP plugin is [found here](https://esgf.github.io/cc-plugin-wcrp/).

The goal of this plugin is to provide a cohesive, extensible, and transparent system that consolidates key checks for WCRP projects, covers at least the minimum requirements for ESGF publication, and produces standardized reporting.

A list of the checks included in the plugin for CMIP7 can be found [here](QC_checks.md).
In addition to the CMIP7 plugin checks, modellers are strongly advised to run the CF-1.11 compliance checks (see example below).

Modellers are strongly recommended to use the latest stable release of the QC checker, which is [v2.4.0](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/v2.4.0).

For known limitations of the wider QC workflow, their publication implications, and how to report unexpected findings, see [QC known issues and reporting](QC_known_issues.md).

### 🚧 Important Caveats

- **Scope is limited**
    - Support **CMIP6**, **CMIP6Plus**, **CMIP7** and **CORDEX-CMIP6**
    - Additional projets will come in the future depending on the resources.

- **Development in progress**:  
    - The framework may still contain **minor bugs**  
    - For CMIP6 data, tests have been mainly made on variables provided to the **Copernicus Climate Data Store**
    - **QC results may change** in future releases and **should not be treated as compliance indicator** .

### 🛠 Development Approach

Historically, QC in ESGF has relied on a patchwork of tools (**PrePARE**, **QA-DKRZ**, **nctime**, and others) each covering different aspects of metadata and data checks. While effective, this fragmented approach introduced redundancy, maintenance challenges, and reduced transparency in QC workflows.  

The framework for the [new WCRP plugin](https://esgf.github.io/cc-plugin-wcrp/) was developed through a **community-driven, iterative process**:

- As a plugin for the **IOOS Compliance Checker** for its modular architecture
- Feature branches reviewed and merged after unit testing  
- Public GitHub repository with issue tracking and a contribution guide
- Development progress tracked via a shared, public QC checklist table

### 📦 How to Get Started

> ⚠️ For **CMIP7** and **CORDEX-CMIP6**, the QC is mandatory and is therefore enabled by default into ESGF publisher. Modellers are nevertheless strongly encouraged to run it prior in their data preparation workflow, in order to identify and fix issues before reaching the publication stage.

> ⚠️ For **CMIP6** and **CMIP6Plus**, the QC is not mandatory and is therefore **_not_** enabled by default into ESGF publisher. However, modellers are strongly encouraged to run it prior in their data preparation workflow, both to comply with ESGF publication requirements (as _PrePARE_ used to do) and to improve metadata consistency and reuse by downstream services such as REF and C3S.

- Installation instructions and basic usage are available here: 📘 <https://github.com/ESGF/cc-plugin-wcrp>
- GitHub release: 🔗 <https://github.com/ESGF/cc-plugin-wcrp/releases>

### ⚙️ Configuration, Usage & Reporting

The plugin can run specific or full QC suites against your NetCDF files. It was designed with a clear separation between definition and logic, ensuring that QC rules remain modular and easy to maintain.

The **configuration** enables simple versioning and sharing of rule sets, while allowing users to quickly copy and customize configurations—for example, by adjusting the list of checks or their severity levels to match a specific project context through a human-readable **TOML files** that control:

- Which checks are run
- Their severity
    - 🚫 **MANDATORY**: Must pass for file/dataset to be valid.
    - ⚠️ **WARNING**: Does not block ingestion or impact critical downstream processes, but highlights issues that should be corrected from a user perspective to ensure data quality and usability.
    - ℹ️ **OPTIONAL**: Informational checks with no impact on validity
- Expected values or constraints where applicable

> ⚠️ Variable information in the CVs originates from the CMIP7 Data Request and is provided to the QC tool by **esgvoc**. It will follow data request releases until the new WCRP Variable Registry is established.


**Usage** is built on the IOOS Compliance Checker, maintaining workflow flexibility for modeling groups that already operate their own QA/QC pipelines. It generates atomic log files per run (at both file and dataset levels) and supports seamless parallel execution, enabling straightforward integration with batch schedulers and large-scale production workflows. 
Example usage:
  ```bash
  compliance-checker -c strict -t wcrp_cmip7:1.0 -t cf:1.11 /path/to/data/file.nc
  ```
In addition the required CMIP7 checks, running the CF checks is strongly recommended.
CF-1.11 is the [minimum CF version required for CMIP7 data](./Global_Attributes.md#table-2-required-global-attributes) (a checker for CF-1.12 and CF-1.13 is not yet available).
Including the option `-c strict` reports checker findings across all severity levels (High, Medium, and Low), including informational checks issued at low severity. 
While only high-severity findings block ESGF publication, addressing medium-severity findings is strongly recommended.

The **reporting system** inherits the IOOS logic, combining output filtering, severity-based scoring, and granular reports suitable for both operational monitoring and expert review. Results can be easily mapped to standard logging levels (info, warning, critical), facilitating integration with existing QA dashboards.

For checking a collection of files, such as the output from an entire simulation, use [`esgf-qa`](https://github.com/ESGF/esgf-qa) to run both the CMIP7-specific `wcrp_cmip7` checks and the CF checks across the collection. It coordinates file-based checking, supports parallel execution, and produces user-friendly aggregated reports. It also performs consistency checks across files and datasets that are not covered by checking each file individually. This greatly simplifies large-scale QC operations and makes results easier to browse, interpret, and integrate into your workflows.
Example usage:
```bash 
$ esgqa -t wcrp_cmip7 -t cf:1.11 -o /path/to/results/output /path/to/simulation
```
Use `compliance-checker` directly for targeted checks on individual files, and `esgf-qa` when preparing larger collections for publication. See the [`esgf-qa` documentation](https://esgf.github.io/esgf-qa/) for installation and usage, and [QC known issues and reporting](QC_known_issues.md) for known limitations and the publication implications of findings.


### 🗣️ How to Contribute and Get Support

If you encounter issues or have suggestions, please **open a GitHub issue** on the project repository:  
👉 <https://github.com/ESGF/cc-plugin-wcrp/issues>

All questions related to these quality control checks should be asked via this route and the developers will 
redirect issues related to other sources of information, e.g. CVs, as appropriate.
Further guidance on reporting QC issues is [available here](./QC_known_issues.md).


## 8.  Archiving/publishing output

The [Earth System Grid Federation (ESGF)](https://esgf.github.io/) will facilitate the global distribution of CMIP7 output.

!!! tip "Documentation in progress"

    Full guidance on the new ESGF-NG (Next Generation) system used for CMIP7 is in development

Data producers should note several key points:

- **Data compliance checking**: [Quality Control (QC) checks](#7-software-for-checking-output) will be required to check that data is in conformance with output requirements outlined in the sections above.
- **Correcting errors**: when errors in published data are discovered, they should be documented using the [ESGF Errata Service][errata-service], and the erroneous datasets retracted. Corrected datasets should be published using an updated dataset version identifier.
- **Replication**: Some data nodes plan to replicate some of the data published by other nodes. This will provide some redundancy protecting against loss of at least some of the data in the event of a catastrophic storage failure at one node. It will also provide a backup source of data when one node is temporarily offline. Not all data will be replicated, so it is recommended that modeling groups retain a backup copy of their model output.
- **Long-term archival**: A “snapshot” of CMIP7 data as it exists at the time of a deadline imposed by the IPCC’s 7th Assessment Report (IPCC-AR7) will be archived at the [IPCC Data Distribution Centre (IPCC DDC)](https://www.ipcc-data.org/).

Further guidance on publishing data to ESGF is [available here](./Guidance_for_ESGF.md).



## 9.  Documentation Process

### Model documentation

The Essential Model Documentation (EMD) is a high-level description of an Earth System Model.

It contains information about model configuration that is helpful to all communities who are expected to make use of the model output, whilst not being so detailed that it becomes too much of a burden on the modelling groups who have to provide the information.

Note that it is not intended to contain all information about a model's formulation.
More detailed documentation than that provided by the EMD is to be found in the references cited as part of the EMD.

The EMD, which has been designed to be applicable to any earth system model, will only be truly valuable when it is provided for all models.
To guarantee this, providing EMD is a mandatory requirement for CMIP7 participation, and the registration of a CMIP7 model will not be possible unless its EMD has been provided.

#### Creating EMD

Online forms will be used to complete the EMD, thereby completing CMIP7 model registration.
The EMD will be automatically validated, reviewed by a human and once accepted the model registration can be completed.
The registration and review process is [documented here](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/).
The online form will also enable those documenting a model to import documentation components from other, already registered models, which can then be edited if required - significantly reducing the time taken to create the content.

The EMD content is stored in GitHub (in JSON files), and may be edited at any time to add further information, or to correct any mistakes. All such changes will go through the usual GitHub-based review process in a fully transparent and traceable manner.

#### EMD structure

The full EMD specification, which contains examples of filled-out EMD entries for model components and grids, may be found at:
<!-- 🗣️ [https://doi.org/10.5281/zenodo.15439551](https://doi.org/10.5281/zenodo.15439551) -->
🗣️ <https://doi.org/10.5281/zenodo.15439551>

Each question asked in the online EMD creation form is accompanied by the relevant guidance, so reference to the full EMD specification should not generally be necessary during the creation process.

EMD comprises the following sections:

- Top-level model
    - A top-level description of the model as whole.
    - Includes model name, family and an overview description.
- Model components
    - A description of each dynamically simulated model component.
    - Includes the component name and family, an overview description, and the relationship to other components.
- Horizontal and vertical grids
    - For each model component, a description of its native grid.
- References
    - References to published work for the top-level model or one its model components.

While not part of the EMD, output grids for regridded data must also be registered via an online form (i.e. for any grid used to report data that is not the model's native grid) - see the [EMD documenation](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/) for further details.



## 10.  CMIP7 organisation and governance

The [CMIP panel](https://wcrp-cmip.org/cmip-governance/cmip-panel/) which is under 
[WCRP ESMO SSG](https://www.wcrp-esmo.org/about/the-esmo-team/the-esmo-scientific-steering-group) 
provides overall guidance and oversight of CMIP activities. 
The CMIP panel sets out the scientific priorities, experiments and protocols for CMIP7. 
Although the [CMIP7 webpages](https://wcrp-cmip.org/cmip-phases/cmip7/) provide additional information 
that may be of interest to CMIP7 participants, 
only the CMIP7 Guide (these pages) provides definitive documentation of CMIP7 technical requirements.
The experiments within the Assessment Fast Track are managed by independent MIP committees, but the 
modelling groups are asked to prepare their model output following a common procedure (Sections 4-7 above).

The WCRP-ESMO Infrastructure Panel (WIP) has responsibility for most of the technical requirements of CMIP. 
The mission, rationale and Terms of Reference for the WIP can be found 
[here](https://wcrp-cmip.org/cmip-governance/wip/).


<!-- links for referencing -->
[global-attributes-latest]: https://doi.org/10.5281/zenodo.17250296
[grids-guidance-latest]: https://doi.org/10.5281/zenodo.15697024
[errata-service]: https://errata.esgf.io/
