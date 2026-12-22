---
layout: default
title: CMIP7 Updates for modelling groups
---

# Updates for Modelling groups

This page will be updated with information of interest to modelling groups that the CMIP IPO has communicated by email (most recent at top).
---
## 21 December 2026

1.	Low (L) land use scenario forcing update
2.	Updated scenario guidance
3.	Temporary suspension of the ESGF Errata and ESGVOC web services over the holiday period
4.	Earth system forcings Panel – open call for members and co-chairs
5.	A big thank you from the IPO!

### 1. Low (L) land use scenario forcing update
The Low (L) land use scenario forcing is now available on the ESGF [here](https://metagrid.esgf-west.org/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22UofMD-landState-l-3-1%22%7D). The final L, ML and LN land use scenario extensions are expected to be delivered by the end of January 2027. All forcings data and documentation can be found at [input4MIPs](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/).

### 2.	Updated scenario guidance
We would like to provide further clarity on extensions, for both emissions and concentrations-driven simulations. For the AFT, all extensions should be run out to 2150 as Tier 1.  If running emissions-driven, esm-scen7-h-ext and esm-scen7-vl-ext are Tier 1 out to 2500.  If running concentrations-driven, scen7-h-ext and scen7-vl-ext are Tier 1 out to 2500.  All other extensions beyond 2150 are Tier 2 and not included in the AFT. Please see updated flowchart attached to email sent 22 December. The relevant [CMIP7 guidance pages](https://wcrp-cmip.github.io/cmip7-guidance/latest/CMIP7/Experiment_set_up_and_Forcings/#scenariomip) will be updated early in 2027.

### 3.	Temporary suspension of the ESGF Errata and ESGVOC web services over the holiday period
Due to heightened cybersecurity risks, the public access to the ESGF Errata and ESGVOC services have been suspended for the following period: **18 December 2026 – 4 January 2027**. More specifically, the scope of this temporary suspension is as follows:

•	**ESGF Errata**: the entire web service is unavailable (errata.esgf.io), including both the consultation of existing errata and the submission of new ones.

•	**ESGVOC**: both the web portal developed for browsing and exploring the controlled vocabularies (esgvoc.ipsl.fr) and its underlying web API are unavailable. However, the ESGVOC Python client available on GitHub and the CV repositories remain fully accessible and are not affected by these measures.

### 4.	Earth system forcings Panel launched - open call for members and co-chairs
The World Climate Research Programme (WCRP) Earth System Modelling and Observations ([ESMO](https://www.wcrp-esmo.org/)) project invites applications and nominations, including self-nominations, for two co-chairs and up to 13 members of a new Earth System Forcings Panel. The Panel will provide sustained scientific leadership, community coordination and strategic oversight for the development, evaluation and provision of forcing datasets required by Earth system modelling and related climate research and assessment activities. It will report to the ESMO Scientific Steering Group and will be supported by the CMIP International Project Office. We welcome applications from forcing data providers, Earth system modellers, integrated assessment modelling and scenario experts, observational scientists, infrastructure specialists and users of forcing datasets across the international climate research community. 

[Find out more details and apply here](https://wcrp-cmip.org/open-call-for-earth-system-forcings-panel-26/)

**Application deadline**: 11:00 UTC, Wednesday 27 January 2027

### 5.	A big thank you from the IPO!
We know we bombard you with emails, requests, surveys and updates so want to take this opportunity to say a massive thank you for all your dedication and hard work during 2026 to start delivering the CMIP7 Assessment Fast Track and wider CMIP7 data. It is great to see 19 models are now publishing data! 


---
## 2 December 2026

1. QAQC software update
2.	Guidance on non-2D grids
3.	Data Request v1.2.2.6 release now available
4.	EMD Live! update
5.	PolMIP update 

### 1. QA QC software update

Following the release of a significant update to the IOOS compliance checker plugin  [“cc-plugin-wcrp” (version 2.4.0)](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/v2.4.0) we would strongly encourage all groups to update their workflows to use this in data preparation and in publication pipelines.

An update to the esgf-qa workflow, which can simplify the running of these compliance checks at scale, has also been [released (version 0.7.0)](https://esgf.github.io/esgf-qa/).

The changes to the cc-plugin-wcrp code have been focussed on improved coordinate validation and greater integration with the ESGVoc vocabulary service.  We do not expect any further substantial changes  to these tools for use with publication of CMIP7 datasets on AFT timescales, but the development team will continue to improve the code through bug fix releases (e.g. to remove false-postitive error reports).

### 2.	Guidance on non-2D grids
Guidance on which grid_label to use when reporting data on non-2D horizontal grids such as global means, zonal means, ocean basin data, site data, and transect data is now available at the [CMIP7 Guidance pages here](https://wcrp-cmip.github.io/cmip7-guidance/latest/CMIP7/Grid_Labels_for_Derived_Products/).

### 3.	Data Request v1.2.2.6 release now available
The latest patch release of the Data Request – v1.2.2.6 - is now available. This includes mostly minor fixes, but will also resolve some publishing issues two notable changes are:

1.	landCoverFrac corrected to allow model-specified vegetation types
2.	definition of “osurf” coordinate corrected to prevent already-produced data failing QC checks..

Full release notes are available: https://wcrp-cmip.org/cmip7-data-request-v1-2-2-6/. 

### 4.	EMD Live! Update
There will be no EMD Live! drop in sessions during December, and will start again in January with reduced frequency. If you require any assistance with your EMD registration then please contact cmip-ipo@esa.int who can organise a one-to-one session. 

### 5.	PolMIP update 
The Policy-aligned Model Intercomparison Project (PolMIP) invites modelling centres to participate in its Phase I experiments, SSP2-com-CMIP7 and VL-CF:

- SSP2-com-CMIP7 explores the implementation of national 2030/2035 NDCs and net-zero pledges, complementing ScenarioMIP current-policy pathway ([SSP2-com documentation link here](https://doi.org/10.5281/zenodo.24244604)).
- VL-CF provides an earlier-action counterfactual aimed at stabilising global warming around 1.5°C ([vl-cf documentation link here](https://zenodo.org/records/21487425)). 

Together with ScenarioMIP reference scenarios and extensions to 2500, these experiments support research on pledge implementation, delayed action, and the effects of overshoot magnitude and duration on regional climate, carbon-cycle feedbacks and long-term recovery. Forcing datasets are available through ESGF input4MIPs, and both emissions- and concentration-driven experiments are supported. Further information about the experiments, including links to the relevant datasets, is available in the [PolMIP experiment overview](https://wcrp-cmip.github.io/cmip7-guidance/latest/CMIP7/Experiment_set_up_and_Forcings/#polmip). Interested centres are welcome to contact Yixiong Lu  and Junting Zhong. The [PolMIP manuscript](https://drive.google.com/drive/folders/1dzAvfFYY2Fh6TXYJ6iZSNuXMy5pHdVZB?usp=drive_link) is now available for preliminary reference.

---
## 18 November 2026

1.	QA/QC issues / Data Request update
2.	Forcings updates

### 1.	Data Request and QA/QC update due imminently  
There is a Data Request patch update planned imminently, along with a QA/QC update as well. These two updates will fix the outstanding QA/QC issues which have been reported.

### 2.	Forcings updates
Please note the following updates regarding CMIP7  forcings:

#### Low-to-negative (LN) land use scenario forcing

- LN land use scenario dataset now available ([data here](https://metagrid.esgf-west.org/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22UofMD-landState-ln-3-1%22%7D))
- ML land use scenario dataset now available ([data here](https://metagrid.esgf-west.org/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22UofMD-landState-ml-3-1%22%7D))

[Full dataset information here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/land-use/#scenariomip).

#### Population density
 As a result of an issue being found, an updated dataset, PIK-CMIP-1-0-2, has been provided. This corrects a bug found in PIK-CMIP-1-0-1 ([see further details here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/population/#pik-cmip-1-0-1)).  The implication of this error on existing simulations (and their predicted climate forcing) is deemed to be small. Therefore, existing model simulations based on PIK-CMIP-1-0-1 do not need to be rerun if such a rerun is not possible. If any modelling centres run historical simulations with both the PIK-CMIP-1-0-1 and PIK-CMIP-1-0-2 forcing, these simulations would be of interest to the Forcings Task Team.

---
## 20 October 2026

1. Forcings ozone and nitrogen
2. QA/QC release
3. CORDEX survey
4. EMD Live!  
5. Citation service drop-ins
6. Please provide an update on your data delivery timeline
7. Where to go if you need support with publication

### Forcings update
#### Ozone and nitrogen deposition
All remaining scenario forcings (L, LN, ML) for ozone ([link here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/ozone/#cmip7_1)) and nitrogen deposition ([link here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/#cmip7_1)) are now available.

#### Land use 
The HL-ext land use scenario forcing data will be published within the next week, but if any centres require it urgently then please contact cmip-ipo@esa.int 

The remaining land use scenarios are expected to be delivered before the end of 2026.

All CMIP7 forcing data and documentation can be found [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/).

### QA/QC release
Following the recent feedback on the QA/QC beta release (v2.4.0b1), as well as the work carried out with the CV Task Team on the structure of branded variables in the CVs, we are pleased to announce that [QA/QC v2.4.0b2 is now available](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/v2.4.0b2)!
This new release addresses most of the issues reported so far.
We encourage all modelling groups currently using or testing beta 1 to [upgrade to beta 2](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/v2.4.0b2) (please note this will require to upgrade esgvoc too and CV snapshots) 

### CORDEX survey to understand data delivery intentions
The CORDEX IPO would like to sincerely thank the modelling centres participating in the CMIP exercise for their invaluable contributions in providing and assessing the data needed to support CORDEX.
The [CMIP7 Data Request](https://bit.ly/CMIP7-DReq-latest) was developed together with a range of stakeholders, to ensure the data needed by different communities was requested from CMIP7 experiments. CORDEX directly created two Opportunities to request the data needed to drive downscaling models. The two such Opportunities are:

1.	[Dynamical Downscaling](https://airtable.com/appKEFuOukJZCNe82/shrGP0V0TXeRSddvq/tbljoSaMlK7m0DunX/viw0evRBr0vqp658c/rec4IRUh8HKcf1HaH)
2.	[Empirical Statistical Downscaling and Emulators](https://airtable.com/appKEFuOukJZCNe82/shrGP0V0TXeRSddvq/tbljoSaMlK7m0DunX/viw0evRBr0vqp658c/recKbsTIeBCWkiD5c)

The CORDEX IPO are asking for you to fill out [this short questionnaire](https://airtable.com/appPqWYVXp5BwI6L9/pagvHBwzuTY3zyXJb/form) to further support the CORDEX community in their planned regional climate modelling activities.

Deadline: 31st October 2026

### EMD Live! Drop-in session time change
The weekly EMD Live! drop-in sessions have moved to accommodate the end of daylight-saving time in some countries. The new times, starting from Monday 26th October, are:

1.	Mondays at 16:00 UTC 
2.	Tuesdays at 08:00 UTC

Please come to the drop-in session that is most comfortable for your time zone.
Modelling groups have found that the ability to talk through the model documentation requirements can significantly speed up the process. The weekly EMD Live! drop-in sessions to support the modelling teams with their model documentation will continue until mid-December.

Webex links are available in the email version of this update. You can also email the CMIP IPO for the Webex link.

### Citation service drop-in sessions
Modelling groups all need to review the data citation entries that are generated by the citation service in response to the publication of their data on ESGF.   The final publication act (that issues a DOI and registers the citation with DataCite) needs to be instigated by the modelling groups themselves. 
 
The CMIP7 Citation Service developers are running a drop-in session for modelling centres on 30 October 2026, across two time slots to cover different time zones. You only need to attend one of the sessions. The aim of the drop-in sessions will be to answer any questions about how to navigate that process. Attendees are expected to have reviewed the overview materials - either the [recording](https://www.youtube.com/watch?si=r-xGhvvbMiyw4N9E&v=SWmx6VN5e7I&feature=youtu.be) and/or the [slide deck](https://zenodo.org/records/22824626).

Drop-in webpages for registration and more details:

- [Session 1: 30 October, 08:00-09:00 UTC](https://wcrp-cmip.org/event/citation-service-modelling-groups-session-1/)
- [Session 2: 30 October, 16:00-17:00 UTC](https://wcrp-cmip.org/event/citation-service-modelling-groups-session-2/)

### Please provide an update on your data delivery timeline
The IPO are asked regularly when data is expected so communities can plan their work. Please can you review your last submission and update with your new data delivery timeline by clicking the relevant link(s) in the table at the end of the email you were sent.

To support downstream activities (e.g., CORDEX, ISIMIP and ISMIP7) and key partners such as IPCC AR7 WGI we are asking you to provide an update on your CMIP7 Assessment Fast Track simulation status using the dedicated centre/model specific links in the table at the end of the email. The status can then be [viewed here](https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data) – you may notice many of the updates are now out of date!

### Where to go if you need support with publication
If you or your colleagues are having any issues with the publication process, we recommend you attend the CDNOT meetings and/or contact the IPO and we can help point you in the right direction.

If you do not receive the CDNOT meeting invites but would like to attend, please contact the CMIP IPO.

---
## 30 September 2026

**Subject:** CMIP7 update: hl and m-ext scenario forcings available now, data delivery updates requested, and new QA/QC version available for testing
 

1. Please provide an update on your data delivery timeline

2.	HL and M-ext scenario land use forcings now available!

3.	QAQC new version beta release available for testing

4.	Reminder: Request from the CMIP Panel: Updated ECS/TCR/TCRE analysis

5.	Where to go if you need support with publication

### 1.	Please provide an update on your data delivery timeline
The IPO are asked regularly when data is expected so communities can plan their work. Please can you review your last submission and update with your new data delivery timeline by clicking the relevant link(s) in the table at the end of the email you were sent.

To support downstream activities (e.g., CORDEX, ISIMIP and ISMIP7) and key partners such as IPCC AR7 WGI we are asking you to provide an update on your CMIP7 Assessment Fast Track simulation status using the dedicated centre/model specific links in the table below. The status can then be [viewed here](https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data) – you may notice many of the updates are now out of date!

### 2.	HL and M-ext scenario land use forcings now available!
We are pleased to let you know that the land use forcing for the HL and M-ext scenarios are now available on ESGF! You can [access the new datasets here](https://metagrid-nersc.west.esgf.io/search?project=input4MIPs&activeFacets=%7B%22institution_id%22%3A%22UofMD%22%2C%22source_version%22%3A%223.1%22%2C%22source_id%22%3A%5B%22UofMD-landState-m-ext-3-1%22%2C%22UofMD-landState-hl-3-1%22%5D%7D). 

The outstanding scenario forcing datasets to be delivered are:

- LN, ML and L ozone and nitrogen deposition (expected imminently)
- HL-ext land use (anticipated end of October)
- LN, ML and L land use (anticipated before end of year)

### 3.	QA/QC new version beta release available for testing
The QA/QC development team have prepared a [beta release of the QA/QC framework](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/v2.4.0b1), including work completed over the past few weeks on coordinate validation, in close collaboration with the CV Task Team.

This release is available for modelling groups willing to test it and provide feedback.

The QA/QC team have already run a number of tests on CMIP7 files, but naturally not on a sufficiently diverse set of datasets to catch every possible issue. We therefore expect that some adjustments will still be needed, particularly regarding the severity levels assigned to some checks.

We are ready to react quickly to any feedback that comes in. Feedback can be left via Issues in the QA/QC GitHub repo.

### 4.	Request from the CMIP Panel: Updated ECS/TCR/TCRE analysis
The CMIP Panel previously led a community paper assessing the equilibrium climate sensitivity (ECS) and Transient Climate Response (TCR) of CMIP6 models (Meehl et al., 2020), compiling estimates across CMIP6 and comparing them with values from earlier CMIP phases. The emergence of a subset of CMIP6 models with notably higher ECS and TCR attracted considerable scientific, policy, and media attention.

To support early understanding of the CMIP7 model ensemble, the CMIP Panel would like to gather preliminary information on expected ECS and TCR/TCRE from participating modelling centres. Collecting these insights ahead of the widespread publication of model data and the availability of results through the Rapid Evaluation Framework would provide an early indication of the characteristics of the emerging CMIP7 ensemble. With the focus of emissions driven runs in CMIP7, the CMIP Panel are keen to emphasise TCR/TCRE over ECS in this analysis. 

In addition to supporting a community paper on CMIP7 ECS and TCR/TCRE, led by the CMIP Panel on behalf of the CMIP7 modelling community, this effort would help facilitate timely and evidence-based communication in response to anticipated interest from the media, policymakers, and the wider public.

Please complete this short survey for each model that your centre/group will contribute to CMIP7 (link is in the email you were sent).

### 5. Where to go if you need support
If you or your colleagues are having any issues with the publication process, we recommend you attend the CDNOT meetings and/or contact the IPO and we can help point you in the right direction.

If you do not receive the CDNOT meeting invites but would like to attend, please contact the CMIP IPO.

---
## 14 September 2026

**Subject:** CMIP7 update: ECS/TCR/TCRE requests, hl availability, citation service drop-ins, and tool/guidance updates

Dear modelling centres

Thank you for your continued engagement and dedication to delivering CMIP data. The latest update can be found below

### 1.	Request from the CMIP Panel: Updated ECS/TCR/TCRE analysis
The CMIP Panel previously led a community paper assessing the equilibrium climate sensitivity (ECS) and Transient Climate Response (TCR) of CMIP6 models (Meehl et al., 2020), compiling estimates across CMIP6 and comparing them with values from earlier CMIP phases. The emergence of a subset of CMIP6 models with notably higher ECS and TCR attracted considerable scientific, policy, and media attention.

To support early understanding of the CMIP7 model ensemble, the CMIP Panel would like to gather preliminary information on expected ECS and TCR/TCRE from participating modelling centres. Collecting these insights ahead of the widespread publication of model data and the availability of results through the Rapid Evaluation Framework would provide an early indication of the characteristics of the emerging CMIP7 ensemble. With the focus of emissions driven runs in CMIP7, the CMIP Panel are keen to emphasise TCR/TCRE over ECS in this analysis. 

In addition to supporting a community paper on CMIP7 ECS and TCR/TCRE, led by the CMIP Panel on behalf of the CMIP7 modelling community, this effort would help facilitate timely and evidence-based communication in response to anticipated interest from the media, policymakers, and the wider public.

Please complete the short survey linked in this original email for each model that your centre/group will contribute to CMIP7.

### 2.	Citation service drop-in sessions this week
These sessions will provide an overview of the Citation Service and offer the opportunity for modelling centre representatives and users of the service to ask questions to the Citation Service team. The session will be repeated across two time slots on Friday 18 September:

- [Session 1: 07:00-08:00 UTC](https://wcrp-cmip.org/event/citation-service-drop-in-session-1/)
- [Session 2: 15:00-16:00 UTC](https://wcrp-cmip.org/event/citation-service-drop-in-session-2/)

For greater detail, see: [CMIP7 Citation Guidance](CMIP7/Citation_Guidance.md). A reminder that CMIP7 data providers will need to review the information on the data citation landing pages and add party information before DOIs can be issued.

Deadline for registration: 17:00 UTC Thursday 18 September 2026.

To register to attend (or to receive the recording and slides) please complete [this form](https://airtable.com/appGEHtbRi0wy6T0x/pag50zMLjcIVcmfNK/form).

### 3.	An update on the HL scenario forcing
We would like to apologise for the ongoing delay to availability of the HL harmonised land use scenario dataset. Despite the best efforts of our provider, a number of issues have emerged delaying finalisation. We will inform you as soon as the data is published on the ESGF.

The outstanding scenario forcing datasets to be delivered are:

- HL land use (see above)
- M-ext, HL-ext land use (anticipated end of October)
- LN, ML and L land use (anticipated before end of year)
- LN, ML and L ozone and nitrogen deposition (expected by end of September 2026)

### 4.	Updates to publication tools
An update to the CMIP7 quality control checks for publication has been released and all groups will need to update to [version 2.3.5](https://github.com/ESGF/cc-plugin-wcrp/releases/tag/2.3.5).   This fixes a bug that prevents the publication of any dataset.

An update to the ESGF publisher ([version 5.5.2](https://github.com/ESGF/esg-publisher/releases#release-v5.5.2)) has been released that corrects an issue that prevented publication of ocean datasets and zonal/global means. 

The [Errata Service](https://errata.esgf.io) has been updated to allow registration of errata relating to CMIP7, CMI6Plus and CORDEX-CMIP6.

### 5.	Documentation updates
Two services which summarise the status of published datasets have been deployed and they can be found via the [CMIP7 Guidance for users](CMIP7/Guidance_for_users.md#1-accessing-cmip7-data) page along with information on tools that can be used to search ESGF.

### 6.	Please provide an update on your data delivery timeline
To support downstream activities (e.g., CORDEX, ISIMIP and ISMIP7) and key partners such as IPCC AR7 WGI we are asking you to provide an update on your CMIP7 Assessment Fast Track simulation status using the dedicated centre/model specific links in the table sent via email. The status can then be [viewed here](https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data) – you may notice many of the updates are now out of date!

Some modelling centres have previously provided different dates for different models within their centre. Those different models are listed separately in the table in your email. If your centre would like to start providing different dates for different models, please let us know and we will create additional links for you to facilitate this.

---
## 23 August 2026
**Subject:** CMIP7 update: h-ext availability, status update and ECS/TCR/TCRE requests

Dear modelling centres,

We would like to highlight the following:

### 1.	h-ext land use scenario forcing now available
 land use scenario extension for the High scenario extension (h-ext) is now available – please see [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/land-use/#cmip7_1) for details and links to the data.

### 2.	Request for latest update on expected first data delivery
We ask that modelling centre representatives ensure the data at [https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data](https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data) is kept up to date to manage expectations of CMIP data users and facilitate support for ESGF publication (dataset publication guidance [here](CMIP7/Guidance_for_ESGF.md#2-dataset-publication)). Please use the relevant link in the table provided in the email from the CMIP IPO to update your model/centres’ status.

Please note you **must have completed the Essential Model Documentation process (details [here](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/))** before publishing data on the ESGF!

### 3.	ECS/TCR/TCRE survey
To support early understanding of the CMIP7 model ensemble, the CMIP Panel would like to gather preliminary information on expected ECS and TCR/TCRE from participating modelling centres. Collecting these insights ahead of the widespread publication of model data and the availability of results through the Rapid Evaluation Framework would provide an early indication of the characteristics of the emerging CMIP7 ensemble. If you have not already done so, please complete the short survey (link provided in the email version of this update) for each model that your centre/group will contribute to CMIP7.

---
## 6 August 2026
**Subject:** CMIP7 update: please read email carefully - latest information and survey request

Dear modelling centres,

Thank you for your continued engagement and dedication to delivering CMIP data. The latest update can be found below:

1.  Request from the CMIP Panel: Updated ECS/TCR/TCRE analysis
2.	Scenario forcings update
3.	ESGF onboarding and data access links
4.	EMD viewer now available
5.	ISIMIP request
6.	Data delivery update reminder (see email)

### 1. Request from the CMIP Panel: Updated ECS/TCR/TCRE analysis
The CMIP Panel previously led a community paper assessing the equilibrium climate sensitivity (ECS) and Transient Climate Response (TCR) of CMIP6 models ([Meehl et al., 2020](https://www.science.org/doi/10.1126/sciadv.aba1981)), compiling estimates across CMIP6 and comparing them with values from earlier CMIP phases. The emergence of a subset of CMIP6 models with notably higher ECS and TCR attracted considerable scientific, policy, and media attention.

To support early understanding of the CMIP7 model ensemble, the CMIP Panel would like to gather preliminary information on expected ECS and TCR/TCRE from participating modelling centres. Collecting these insights ahead of the widespread publication of model data and the availability of results through the Rapid Evaluation Framework would provide an early indication of the characteristics of the emerging CMIP7 ensemble. With the focus of emissions driven runs in CMIP7, the CMIP Panel are keen to emphasise TCR/TCRE over ECS in this analysis. 

In addition to supporting a community paper on CMIP7 ECS and TCR/TCRE, led by the CMIP Panel on behalf of the CMIP7 modelling community, this effort would help facilitate timely and evidence-based communication in response to anticipated interest from the media, policymakers, and the wider public.

**Please see email version of this update for survey link. If you cannot find this, please contact the CMIP IPO.**

### 2. Scenario forcings update
**NEW DATA**: The latest simple plumes for anthropogenic aerosols in extended CMIP7 scenarios (Version SP v2.1) can be found at [Fiedler et al., 2026](https://doi.org/10.5281/zenodo.21671953).

**DATASET UPDATE**: Please note as a result of an issue being found ([this comment](https://github.com/PCMDI/input4MIPs_CVs/discussions/464#discussioncomment-17835122)), aviation data needs to come from files with a different source ID than the rest of the data. For aviation data, files with source IDs of the form IIASA-IAMC-\*-ext-1-1-2 should be used. For all other data, files with source IDs of the form IIASA-IAMC-\*-ext-1-1-1 should be used.

For full details and links to the data please see the guidance pages [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/#cmip7_1).

**DELAY IN DATA AVAILABILITY**: We apologise for the delay to the delivery of the following land use scenario and scenario extension data:

- HL land use scenario data (to 2100)
- H, HL, M and VL land use scenario extensions (2105-2500)

For links to all scenario forcing data please see [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/#scenariomip).

Outstanding data will become available in the coming months:

- LN and ML land use, ozone and nitrogen deposition scenario data (anticipated early October).
- M and HL land use scenario extension data (anticipated early October).
- L land use, ozone and nitrogen deposition scenario, and remaining land use scenario extension data (anticipated before end 2026)

### 3. ESGF onboarding and data access update
The two ESGF-NG index nodes are now available for modelling centres’ onboarding – for full information see [ESGF onboarding webpages](https://github.com/ESGF/esgf-ng-onboarding/tree/main) 

Once published, all CMIP7 data will be available at:

- [Metagrid](https://metagrid.esgf-west.org/search)
- [ESGF-West API](https://discovery.west.esgf.io/)
- [ESGF-East API](https://api.stac.esgf.ceda.ac.uk/)

### 4. EMD viewer now available
We now have a viewer available for the Essential Model Documentation (EMD), making it easier to see all the linked information for each source, once it has successfully passed through all stages of the EMD.

You can explore the [EMD Viewer here](https://emd.wcrp-cmip.org/docs/Model/?model=ec-earth3-esm-1-1).

**PLEASE NOTE**: All models must complete the EMD process before being able to publish CMIP7 data!

### 5. ISIMIP request
Dear CMIP7-ScenarioMIP modellers, 
After finishing the pre-processing of the required Direct Human Forcing data and getting access to the first ESM simulations from EC-Earth (picontrol, historical, H and VL) we are about to start the ISIMIP4b-Fast Track with the release of the first input data package to the impact modelling community. We will be very happy to add additional ESMs to the input data package to hopefully still enable CMIP7-based impact simulations for the AR7 although the IPCC-WGII submission deadline may already be in May next year. If your simulations are already finished or about to be finished it would be great to let us know (isimip-data@pik-potsdam.de). Then we could already exchange the data for bias-adjustment or announce the availability of the additional simulations in the email to the ISIMIP modellers associated with the release of the first ISIMIP4b input data package that is planned for the second week of August. Ideally we would need these variables, where ESMs not providing all ocean variables can nevertheless be included.   
Thank you so much for your support!  
Katja, on behalf of the ISIMIP coordination team

### 6. Data delivery update reminder
Please see email for centre/group specific links to provide the latest update
To support downstream activities (e.g., CORDEX, ISIMIP and ISMIP7) and key partners such as IPCC AR7 WGI we are asking you to provide an update on your CMIP7 Assessment Fast Track simulation status using the dedicated centre/model specific links in the table below. The status can then be viewed [here](https://wcrp-cmip.org/cmip-phases/cmip7/#when_to_expect_cmip7_data) on the CMIP website.
 
Some modelling centres have previously provided different dates for different models within their centre. Those different models are listed separately here. If your centre would like to start providing different dates for different models, please let us know and we will create additional links for you to facilitate this.

---
## 10 July 2026
**Subject:** CMIP7 UPDATE: please read email and link carefully for latest information

Dear modelling centres,
 
Thank you for your continued engagement and dedication to delivering CMIP data. The latest update can be found below and at Updates for modelling groups:

- Scenario forcings update
- Experiment naming update and data request release
- Data citation service
- Energy Consumption and Carbon Footprint TT survey
- Data delivery update reminder
  
### Scenario forcings

Following our update on 19 June regarding an issue with CEDS CMIP7 aviation emissions data for 2023, the updated aircraft data (with fixed seasonality) is now available here.
 
The final Medium (M) and High-to-Low (HL) scenario forcings for land use, ozone and nitrogen deposition are now available:
- [Land use](https://metagrid.esgf-west.org/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22UofMD%22%7D&textInputs=%5B%22land%22%5D)
- [Ozone](https://metagrid.esgf-west.org/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22UofMD%22%7D&textInputs=%5B%22land%22%5D)
- [Nitrogen deposition](https://metagrid.esgf-west.org/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22UofMD%22%7D&textInputs=%5B%22land%22%5D)
 

The next set of scenarios to be produced for these three forcings will be Low-to-Negative (LN) and Medium-to-Low (ML) and are expected to be available by end of September 2026. This will then leave Low (L) which will be made available before end of the year.
 
All forcing datasets can be accessed from the [input4MIPs webpages](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/), however the documentation pages for the three datasets above are not yet updated to reflect the publication of the datasets. You can track the [status of these here](https://github.com/PCMDI/input4MIPs_CVs/issues/459).

### Experiment naming update and data request release

An issue has been reported with incorrect updates to experiment ids in the [Data Request v1.2.2.4](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-4/). The issue is only with lower case letters being used instead of upper case letters (e.g. picontrol instead of piControl). This will be corrected in a new release, which should be available from mid July. 
 
### Data citation service

Information on the CMIP7 citation service is now available here and further information will be distributed once data is being published.
 
### Energy Consumption & Carbon Footprint Task Team survey

We urgently remind modelling centres to complete the data protection form and energy use spreadsheet sent to all modelling centre scientific and technical leads on the 9th February 2026.  

If you have not received a link to your survey spreadsheet, or require personal assistance to complete the spreadsheet please [contact the task team](mailto:energy-carbon-questionnaire@wcrp-cmip.org/). 


[How-to-guide for the spreadsheet](https://github.com/WCRP-CMIP/cmip7-guidance/blob/docs/docs/How_to_Guides/Energy_Consumption_and_Carbon_Footprint_Spreadsheet.md) 

---
## 19th June 2026

**Subject**: Notice of issue with CEDS CMIP7 aviation emissions data for 2023, and consequently, all scenario data (which uses 2023-historical seasonality for anthropogenic emissions).

Dear Modelling centres (science and forcings contacts),

We would like to make you aware of an error that has been identified in the seasonality of aircraft emissions in the scenario forcing. The issue stems from an error in the 2023 seasonality, which was subsequently used for the scenario emissions. Please note this issue does not affect the CMIP7 historical simulations (which end in 2021).

### Issue detail

An input processing error in the Carbon Monitor data used to generate the monthly air seasonality has caused some January-June 2023 aviation values to be inadvertently counted twice. This has resulted in:

1.	Artificially inflated aviation emissions during the first half of 2023
2.	Suppressed emissions during the second half of 2023
3.	An unrealistic seasonal profile compared with surrounding years

### Impacts and proposed action

The CMIP Forcings TT co-leads have completed some further investigation to determine the impact of this issue in the seasonality on ozone simulation for 2023. They, together with the ozone dataset provider, have concluded that the impact is likely small, can be treated as a forcing uncertainty, and is not significant enough to warrant a rerun of ozone forcing simulations. 

They encourage ESMs (with full chemistry) that have not yet started their ScenarioMIP simulations to use the corrected emissions, once available. Those that have already completed the simulations can decide whether to rerun depending on their resources and any other demands.

### When will the corrected emissions data be available?

Corrected emissions for all scenarios will be available from the ESGF (via the input4MIPs portal) by Friday 26 June. If you have any questions, please raise an issue or start a discussion at <https://github.com/PCMDI/input4MIPs_CVs/discussions> 

Best wishes,

CMIP IPO on behalf of CMIP Forcings Task Team and CMIP Panel Co-chairs

---

## 9th June 2026

Dear All,

The CMIP Essential Model Documentation (EMD) team are holding regular online drop-in sessions "EMD-Live!" to support modelling centres who are completing their CMIP7 model documentation.

The aim of the sessions is to help modelling centres to progress through the EMD process alongside the live reviewing of your submissions. EMD-Live! sessions will be held every week on Mondays at 15:00 UTC and Tuesdays at 07:00 UTC throughout June and July. You will have received calendar invites for these sessions.

If you would prefer a one-to-one session with the EMD team, please contact [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int) with your availability and we can arrange this for you.

Best wishes,

CMIP IPO

---

## 4th June 2026

This update includes:

1.	ESGF-NG update
2.	Essential Model Documentation (EMD) update and reminder
3.	Upcoming Data Request patch release
 
### ESGF-NG publishing update
ESGF-NG is now ready to publish CMIP7 data! 

We strongly recommend engaging with the [Climate Data Node Operations Team (CDNOT)](https://wcrp-cmip.org/cmip7-task-teams/cdnot/) to obtain support with the publication process.

Machine readable interfaces are available via the links below, and updates to metagrid (for humans) will be announced once the first data has been published.  Within the new data structure there are two search indices,  east and west, which will be kept synchronised.
Machine readable interfaces:

- <https://search.west.esgf.io/>
- <https://search.east.esgf.io/>

### EMD update and reminder
The [Essential Model Documentation](https://emd.wcrp-cmip.org/docs/) is a required step for contribution towards CMIP7. Over the last month the review process has accelerated and we strongly encourage modelling groups to engage with this process around a month before preparing data for publication. There are two key phases of the EMD process:

1. Registration of model and output grids: this ensures that a grid label is available for your data. Each distinct grid on which data is published requires a corresponding label. (Since many common grids have been registered, this step may have been completed by other members of the community.)
2.	Registration of models and their components: this will finalise the source_id needed for producing publishable output data.

Producing standardized (CMORized) data requires both grid labels and source_id. Modelling groups should be able to use the allocated grid labels once the first phase is completed, and an assumed source_id, following the [guidance](CMIP7/Source_ID_guidance.md), can be used while the second phase is in progress. Both phases of the EMD process must be completed before ESGF publication can begin.

#### Monitoring the status of your EMD submissions
If you would like to monitor the status of your submissions to the EMD repository, you can [enter your GitHub ID here](https://emd.wcrp-cmip.org/docs/Progress_Tracker.html). This tracker will show what you have submitted and which of those have been merged, are in progress by the EMD, or require you to make changes/respond to queries. 

!!! info "View your registered model"
    Once your EMD Model registration (Step 4) is merged, view your registered model and assigned `source_id` at: [EMD Model Documentation](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/Model/)

#### Where can I get more help?
For questions or queries, please send an email to emd@wcrp-cmip.org. We have also compiled some FAQs you might find useful [here](https://emd.wcrp-cmip.org/docs/FAQ/).

#### How can I help speed up the EMD process?
They key way to speed up the registration process is to increase our pool of reviewers. Those submitting EMD for their centres will be best placed to review other people’s submissions. We estimate the time committent for reviewers is ~30 minutes per week.

[Sign up to help with reviewing here.](https://airtable.com/apphXCUgASIeT6jCz/pag2oVCHWXFCkJQ3A/form)

### NEW: Institution registration for CMIP7 (ACTION REQUIRED)
To ensure that the institution identifiers are correctly understood by the publication infrastructure, a change as been made that requires all modelling groups to use a simple set of forms to register institution member ids and institution ids.

The institution id is directly used within the data preparation and publication process, while the introduction of an institution member id allows multiple institutes using the same institution id to be appropriately identified. See the [CMIP7 guidance pages](CMIP7/cv_registration.md#2-registration-forms) for details and for links to the registration forms.

### Data Request updates
A patch release (v1.2.2.4) of the CMIP7 Data Request for AFT production will be released this week to correct minor issues in the previous version (v1.2.2.3, released 19 Dec 2025). Release notes will be [available here](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-4/). Less than 1% of DR variables are affected by the v1.2.2.4 release.

Following the initial phase of CMIP7 AFT production, an Unharmonised component of the Data Request will exist to facilitate requests by Community MIPs that are not aligned with the AFT timescale. The Harmonised component of the Data Request, which was developed in a community-led process facilitated by the Data Request Task Team and CMIP IPO, is intended for AFT production. The Unharmonised component will involve MIP-defined requests subject only to transparent technical requirements, supported by a simplified workflow (e.g. python tools, variable spreadsheets) designed to help MIPs select subsets of variables from a centralised registry of variables and share their requests with participating modelling centres. Community MIPs interested in this process are encouraged to let the CMIP IPO know their planned timeline.

---

## 22nd May 2026

This update contains information on:

   1. ESGF-NG update
   2. Essential Model Documentation
   3. CMOR updates and tables
   4. Quality control
   5. Upcoming Data Request patch release

### ESGF-NG update
The ESGF project leadership have set a new date of 1st June for the ability of ESGF-NG to publish CMIP7 data. The development teams are working tirelessly to ensure that the last pieces of infrastructure are available and are appropriately configured. We apologise for any confusion or inconvenience the delay may have caused.

Modelling groups who are keen to engage with the publication process within the next month should alert the CMIP IPO (cmip-ipo@esa.int) immediately. We strongly recommend engaging with the [Climate Data Node Operations Team (CDNOT)](https://wcrp-cmip.org/cmip7-task-teams/cdnot/) to obtain support with the publication process.

### Essential Model Documentation (EMD)
The Essential Model Documentation is a required step for contribution towards CMIP7. Over the last month the review process has accelerated and we strongly encourage modelling groups to engage with this process around a month before preparing data for publication. There are two key phases of the EMD process:

   1. Registration of model and output grids: this ensures that a grid label is available for your data. Each distinct grid on which data is published requires a corresponding label. (Since many common grids have been registered, this step may have been completed by other members of the community.)
   2. Registration of models and their components: this will finalise the source_id needed for producing publishable output data.
   
Producing standardized (CMORized) data requires both grid labels and source_id. Modelling groups should be able to use the allocated grid labels once the first phase is completed, and an assumed source_id, following the [guidance](CMIP7/Source_ID_guidance.md), can be used while the second phase is in progress. Both phases of the EMD process must be completed before ESGF publication can begin.

[EMD drop-in sessions](https://wcrp-cmip.org/event/emd-user-drop-in-session-1/) for modellers have been scheduled for 28 May to assist with the process. Modellers may contact the CMIP IPO (cmip-ipo@esa.int) to arrange a meeting with the EMD team to help advance their EMD submissions if they are facing significant timeline pressure.

### CMOR updates and tables
CMOR developers are continuing to test and respond to issues raised by users testing out the data delivery process. A CMOR v3.15.1 version is now available with the latest updates needed to ensure that core variables for CMIP7 are correctly processed.

### Quality control
As noted in the CMIP7 guidance pages there is a [wcrp-cmip7 plugin](https://github.com/ESGF/cc-plugin-wcrp) for the IOOS/compliance checker plugin that will be used to ensure compliance with data standards for CMIP7 as part of the publication system. Modelling groups are strongly encouraged to test their datasets for compliance prior to publishing.

### Upcoming Data Request patch release
We anticipate a Data Request patch update (v1.2.2.4) will be released within the coming weeks providing minor update and fixes. The updates will be well documented so you can easily see what has changed. We expect data publication to continue to support recent versions of the Data Request and will confirm the range of valid versions on the guidance pages in the near future. 

---

## 14th April 2026

This update contains information on:
1.	Scenario forcings update (H and VL ozone and nitrogen deposition now available!)
2.	Publishing CMIP7 data to ESGF
3.	New CMOR version availability
4.	Rapid Evaluation Framework (REF) – Quality checklist
5.	Request from ISIMIP
    
### Scenario forcings update
#### Ozone and nitrogen deposition scenario forcing data (VL and H) now available
[Ozone](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/ozone/#cmip7_1) and [nitrogen deposition](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/#cmip7_1) forcing is now available for the VL and H ScenarioMIP simulations. There are also zmta (temperature) files available for ozone. These provide the temperature output that is consistent with the provided ozone files. This may be useful for those wishing to post-process the ozone forcings into other forms.

**As a result, all forcings required to run the VL and H ScenarioMIP simulations are now available.**

#### Gridded emissions update
Updated versions of the emissions forcing for the VL and H ScenarioMIP scenarios have been released (see source IDs: [IIASA-IAMC-vl-1-1-1](https://esgf-node.ornl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22IIASA-IAMC-vl-1-1-1%22%7D) and [IIASA-IAMC-h-1-1-1](https://esgf-node.ornl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22IIASA-IAMC-h-1-1-1%22%7D)). This update fixes an issue with the biomass burning emissions (which are all zero in IIASA-IAMC-vl-1-1-0 and IIASA-IAMC-h-1-1-0). If you do not use biomass burning emissions, you do not need to re-run. Otherwise, please re-run to use the correct values (#432).

Emissions (both anthropogenic and biomass burning) forcing for all ScenarioMIP scenarios is now available (see source IDs of the form IIASA-IAMC-*-1-1-1)

#### Further scenario availability
Complete datasets are available for:
 - [Greenhouse gas concentrations](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/greenhouse-gas-concentrations/#scenariomip)
 - [Stratospheric volcanic SO2 emissions and aerosol optical properties](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/stratospheric-volcanic-so2-emissions-aod/#scenariomip)
 - [Solar](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/solar/#scenariomip)
 - [Population density](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/population/#scenariomip)

The latest dataset information can be found [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/) and issues/questions can be raised on the [input4MIPs Github](https://github.com/PCMDI/input4MIPs_CVs/discussions).

### Publishing CMIP7 data to ESGF

The ESGF-NG is planned to be open for CMIP7 data publishing on Monday 11 May 2026. To publish CMIP7 model output, modelling groups will need to ensure they:
 - [Complete EMD and output grid(s) registration](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/) before writing CMORized netCDF files.
 - Ensure their CMORized netCDF files pass the mandatory CMIP7 QA/QC checks (non-compliant datasets risk removal from ESGF).
 - Update their data node to use the latest ESGF publishing software.

Full details of these steps are available from the [CMIP7 Guidance webpages](index.md), specifically in the [Guidance for modellers](CMIP7/Guidance_for_modellers.md) and [Guidance for data managers](CMIP7/Guidance_for_ESGF.md) sections. Key steps for data preparation and publication readiness are also outlined in the slides from [CMIP 2026 workshop WIP session](https://zenodo.org/records/18934629) (slides 30-36). Published data will become discoverable online via the ESGF Metagrid search interface and other tools.

### New CMOR version

v3.14.2 CMOR (the minimum version needed for CMIP7 publication) will be available very soon, likely within the next week.

### Rapid Evaluation Framework (REF) – Quality checklist

Those modelling centres who wish to be REF-ready can now access the Climate-REF Quality checklist, which is [available here](https://zenodo.org/records/18915234).

### Request from ISIMIP

[Note: Centres who indication intention to deliver H and VL scenarios for downstream activities by 1 July in the November 2025 survey have already received this request directly]

Dear modelling teams,

From the [ISIMIP](https://www.isimip.org/) project we are very much interested in your ESM simulations for CMIP7-ScenarioMIP! We have not yet given up the hope to enable cross-sectorally consistent CMIP7-based impact model simulations and associated assessment as input for the AR7. However, as time is running and the forcing data for the VL and H scenario we will consider in the ISIMIP4-Fast Track will only become available now, we are wondering whether we can save some time by already bias-adjusting the potentially already finished pre-industrial and historical simulations. Could you maybe let us know whether you have already finalized these runs and could give us access to them? Then we could already get used to handle these simulations and estimate the transfer functions required for the bias adjustment. It would be extremely helpful for us!

 For us it would be also very important to learn whether you have started from emission or concentration driven runs. Emission driven runs may need a slightly different procedure for the bias-adjustment on our side (potentially matching the simulated and observed climate data in the same historical global warming window instead of time window). We would be very happy if you could give us the opportunity to test that by providing access to the pre-industrial and historical runs even before the future projections will become available.

Thank you so much for support and willingness to enable the impact model simulations within the ISIMIP4-FT hopefully in time for the AR7!

Kind regards
Katja from the ISIMIP coordination team (katja.frieler@pik-potsdam.de)      

---

## 20th March 2026
There is an update to the nitrogen deposition data (new data is published under source ID FZJ-CMIP-nitrogen-2-0). However, if you already have simulations that use the previous version (source ID FZJ-CMIP-nitrogen-1-2`), you do not need to re-run. Further details below and at https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/

As a result of an issue being found ([#425](https://github.com/PCMDI/input4MIPs_CVs/issues/425)), a new version of the nitrogen deposition forcing has been released.

* Modelling centres who have already run their piControl and/or historical simulations do not need to re-run.
* Modelling centres who have not yet started their piControl and/or historical simulations should use the FZJ-CMIP-nitrogen-2-0 data.
For further details about the error and recommended action, please see the nitrogen deposition dataset page https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/.

If any modelling centres run piControl and/or historical simulations with both the FZJ-CMIP-nitrogen-2-0 and FZJ-CMIP-nitrogen-1-2 forcing,
these simulations would be of interest to the Forcings Task Team. ([#427](https://github.com/PCMDI/input4MIPs_CVs/pull/427))

---

## 26th February 2026

A further update on CMIP7 future forcings availability, the simple plumes aerosol data for the scenarios VL and H are now published:
 
Fiedler, S., & Azoulay, A. (2026). CMIP7 Climate Forcings Dataset: Simple plumes for anthropogenic aerosols in H and VL scenarios (SPv2.1) [Data set]. Zenodo. <https://doi.org/10.5281/zenodo.18713154> 

And available through input4MIPs at <https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/aerosol-optical-properties-macv2-sp/#cmip7_1>

If you find an issue, please [create an issue on GitHub](https://github.com/PCMDI/input4MIPs_CVs/issues/new?template=data_issue.md) so that the identification and resolution of this issue is publicly accessible. Emails sent to centres are being archived at <https://input4mips-cvs.readthedocs.io/en/latest/forcings-email-archive/>

Thank you to the dataset providers, Stephanie Fiedler and Alon Azoulay, for all their efforts.

---

## 24th February 2026

### Updates to CMIP7 Guidance pages

Several recent updates have been made  to the [CMIP7 Guidance and Documentation webpages](index.md). These include:

- Section listing updates for modellers so you don’t have to hunt through your emails: [Updates for Modellers](Updates_for_Modellers.md)
- EMD registration open to beta testers
- Energy Consumption and Carbon Footprint metrics spreadsheet 
- Experiment set up and forcing guidance (initial version, further updates expected)
- Quality Control (QC) guidance for CMIP7 and for those modelling centres wishing to be REF-ready
- List of key domain names – useful if you need to  whitelist these within your organisation

### Essential Model Documentation

To register a model for inclusion in CMIP7 the [Essential Model Documentation (EMD)](https://doi.org/10.5281/zenodo.15439551) must be provided. The EMD registration forms are now available for beta testers, and documentation is available at <https://emd.wcrp-cmip.org/docs>. Model output grids must also be registered using these forms.

You can track the progress of your EMD submissions using the [Progress Tracker](https://wcrp-cmip.github.io/Essential-Model-Documentation/docs/Progress_Tracker.html) — simply enter your GitHub ID to monitor what's been submitted, what's in review, and what needs revision.

Note that while a spreadsheet was recently circulated (21st December) to help modellers collaboratively gather this information, completion of the EMD github forms will be required. Since the EMD and grid registrations will be reviewed prior to acceptance, modellers are advised to complete these steps at least 2-3 weeks before beginning to write CMORized netcdf files.

### Energy Consumption and Carbon Footprint Metrics Spreadsheet

On the 9th February, the Energy Consumption & Carbon Footprint Task Team circulated a spreadsheet to modelling centres for collection of HPC energy usage metrics from model experiments during CMIP7. This data will be used to estimate the carbon footprint of CMIP7 modelling activities. 

A [Scribehow](How_to_Guides/Energy_Consumption_and_Carbon_Footprint_Spreadsheet.md) is available to help you navigate and complete the spreadsheet. Tier 1 metrics are strongly recommended to complete, and are the minimum information required by the Task Team to produce estimates of the carbon footprint. A comprehensive [guideline document](https://doi.org/10.5281/zenodo.17464966) is also available, and we invite any Modelling Centres to contact us with any questions: <energy-carbon-questionnaire@wcrp-cmip.org> 

### Experiment set up and forcing guidance

Information on the forcings to be used for each experiment are being added to the guidance pages [here](CMIP7/Experiment_set_up_and_Forcings/index.md). These pages currently contain an initial set of documentation about a subset of the CMIP7 AFT experiments and there are plans to extend this set in the coming weeks.

### Quality Control

Quality Control (QC): the prototype software for checking compliance of CMORized netcdf files with CMIP7 data standards can be found here: <https://esgf.github.io/cc-plugin-wcrp/>. In order to publish CMIP7 model output to ESGF, it will be **mandatory** that netcdf files pass the High-severity checks performed by this tool. Non-compliant data may be removed from ESGF search indices. 

Note that this compliance checker plugin should still be considered beta software and changes may be made to its function as early adopter testing continues. There has been limited testing using sample CMIP7 data. 

An update to the [guidance pages](CMIP7/Guidance_for_modellers.md#7-software-for-checking-output) will be made as new versions of this software becomes available. Modelling centres are strongly encouraged to run the QC tool prior to ESGF publication in order to catch and fix potential errors early. CMOR tool users would expect to produce compliant files.  We encourage all modelling centres to run the  compliance checker plugin for CMIP 7 once it is issued for general release.

### Rapid Evaluation Framework

Those modelling centres that wish to be REF- ready should keep an eye on the [**Model Output Requirements** section](CMIP7/Guidance_for_modellers.md#5-model-output-requirements) for the forthcoming quality checklist.

### Domains to whitelist

There is a dedicated [page listing domain names](CMIP7/Domain_names.md) relevant to CMIP7 activities that might be useful to review and ensure that individual modelling centre institutional fire walls allow access.  Updates to the list are via issues/pull requests on GitHub.

---

## 24th February 2026

### CMIP7 forcings: land use for H,VL scenarios

The land use forcing data for the H and VL scenarios are now available – please see details at <https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/land-use/#cmip7_1> and direct links below:

- [UofMD-landState-vl-3-1](https://esgf-node.ornl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22UofMD-landState-vl-3-1%22%7D)
- [UofMD-landState-h-3-1](https://esgf-node.ornl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%22UofMD-landState-h-3-1%22%7D)

If you find an issue, please [create an issue on GitHub](https://github.com/PCMDI/input4MIPs_CVs/issues/new?template=data_issue.md) so that the identification and resolution of this issue is publicly accessible.

Thank you to the dataset providers, Louise Chini and George Hurtt, for all their efforts.


---

## 16th February 2026

### CMIP7 forcings: piControl update

Further to the update circulated on 12 February, there has been an iteration on the recommendation for piControl as follows:

### Recommendation for pre-industrial control
The piControl forcing should come from files with the source ID FZJ-CMIP-ozone-1-2 data, (there are no specific piControl files available in the FZJ-CMIP-ozone-2-0 data). Note that this guidance differs from the email communication sent by the CMIP IPO on 12 February 2026.

For pre-industrial control, there are two options. The first is the monthly climatology file (frequency value of monC). This dataset averages over a longer simulation, essentially removing variability like the QBO. If you wish to use this forcing for your piControl, simply apply it on repeat.

The second is a transient file which has a time range equal to 182901-184912 in the filename. This file is found in the same directory as the historical forcing so please be careful to only use it for piControl and do not include it in historical forcing. This transient piControl forcing includes the QBO signal but uses average solar forcing and repeating 1850 emissions. If you wish to use this forcing for your piControl, simply apply it on repeat.

For full details on the ozone dataset please see [Ozone concentrations - input4MIPs Controlled Vocabularies (CVs)](https://input4mips-cvs--413.org.readthedocs.build/en/413/dataset-overviews/ozone/)

---

## 12th February 2026

### CMIP7 forcings: modelling centres’ update

This update provides the status of the delivery of the CMIP7 forcing datasets including an important notification on the historical ozone (v1.2) dataset. The homepage for CMIP7 Forcings datasets can be found [here](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-forcing-datasets/).

**Request for feedback**
Given the update on the error in v1.2 historical ozone dataset and scenario forcing data availability below, we would ask modelling centres to provide feedback by completing [this form ](https://airtable.com/applbQctZtl09L2Ga/pagKlDzoY8Fd0KCLL/form).

**IMPORTANT: Updated dataset to address discontinuity between the PI control climatology and the historical ozone**
A member of the community raised an issue with a discontinuity between the piControl climatology and the historical ozone. The full discussion is at <https://github.com/PCMDI/input4MIPs_CVs/issues/400>

The ozone forcing providers have uploaded an updated version (v2.0) of the historical ozone concentrations to correct for the discontinuity in v1.2. The new historical ozone forcing v2.0, which can be found at [this link](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22institution_id%22%3A%22FZJ%22%2C%22source_version%22%3A%222.0%22%7D), has an increased historical ozone burden of about 10% (primarily due to a vertical shift in the stratospheric ozone distribution). 

The CMIP Panel co-chairs are recommending that, for modelling centres who rely on ozone as an external forcing, piControl, historical, and other relevant DECK (e.g., AMIP), simulations should be re-run with the v2.0 ozone if possible. For the piControl simulation, the 1850-1870 mean of v2.0 should be used (no specific piControl file will be produced for v2.0). 
For those modellers who are not be able to repeat the piControl simulations, using the v1.2 PI climatology or the 1829-1849 20251025 v1.2 data is fine, since it is expected to be close to the 1850-1870 mean of v2.0. 

However, it is preferable for a new historical simulation to be run with v2.0, if possible, and in advance of starting scenario simulations. If any modelling centres cannot re-run their historical simulations, they should contact the ozone forcing providers for guidance on use of future scenario ozone forcing files.

If any modelling centres run historical simulations with both v1.2 and v2.0 forcing, these simulations would be of interest to the Forcings Task Team.

**Available CMIP7 scenario forcing datasets**
To access the summary of CMIP7 ScenarioMIP datasets click [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/#cmip7_1). The following scenario forcing datasets for the High (H) and Very Low (VL) scenarios are finalised and are now available:

(1) Anthropogenic short-lived climate forcer (SLCF) and CO2 emissions: [IIASA-IAMC-vl-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22institution_id%22%3A%22IIASA-IAMC%22%2C%22source_version%22%3A%221.0.0%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22source_id%22%3A%22IIASA-IAMC-vl-1-0-0%22%7D); IIASA-IAMC-h-1-0-0 (DOI: [10.5281/zenodo.17981825](https://doi.org/10.5281/zenodo.17981825).)

(2) Open biomass burning emissions: [IIASA-IAMC-vl-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22institution_id%22%3A%22IIASA-IAMC%22%2C%22source_version%22%3A%221.0.0%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22source_id%22%3A%22IIASA-IAMC-vl-1-0-0%22%7D); IIASA-IAMC-h-1-0-0  (DOI: [10.5281/zenodo.17981825](https://doi.org/10.5281/zenodo.17981825).)

(4) Greenhouse gas concentrations: [CR-vl-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22CR%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22CR-vl-1-0-0%22%7D); CR-h-1-0-0 (DOI: [No DOI provided](https://doi.org/dev-test).)

(6) Stratospheric volcanic SO2 emissions and aerosol optical properties: [UOEXETER-ScenarioMIP-2-2-2](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22uoexeter%22%2C%22source_version%22%3A%222.2.2%22%2C%22source_id%22%3A%22UOEXETER-ScenarioMIP-2-2-2%22%7D) (No DOI provided)

PLEASE NOTE: Version 2.2.1 of the ScenarioMIP stratospheric aerosol optical properties has been updated to version 2.2.2 to fix an issue with the tropospheric mask. This issue resulted in a ~10% discrepancy between pre-industrial and ScenarioMIP stratospheric aerosol optical depth. Version 2.2.1 has been deprecated and version 2.2.2 (accessible [here]()) should be used for ScenarioMIP runs. This only applies to ScenarioMIP files, stratospheric aerosol optical properties for DECK simulations are unchanged (version 2.2.1). 

(9) Solar: [SOLARIS-HEPPA-ScenarioMIP-4-6](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22SOLARIS-HEPPA%22%2C%22source_version%22%3A%224.6%22%2C%22source_id%22%3A%22SOLARIS-HEPPA-ScenarioMIP-4-6%22%7D) (No DOI provided)

(12) Population density: [PIK-vl-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-vl-1-0-0%22%7D); [PIK-ln-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-ln-1-0-0%22%7D); [PIK-l-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-l-1-0-0%22%7D); [PIK-ml-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-ml-1-0-0%22%7D); [PIK-m-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-m-1-0-0%22%7D); PIK-[hl-1-0-0](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP7%22%2C%22target_mip_list%22%3A%22ScenarioMIP%22%2C%22institution_id%22%3A%22PIK%22%2C%22source_version%22%3A%221.0.0%22%2C%22source_id%22%3A%22PIK-hl-1-0-0%22%7D); PIK-h-1-0-0 (No DOI provided)

Please note that the[ van Vuuren et al. (2025) paper](https://egusphere.copernicus.org/preprints/2025/egusphere-2024-3765/egusphere-2024-3765.pdf) has been resubmitted with updates to two scenario names (VLLO becomes VL and VLHO becomes LN) plus a new scenario (HL). The updated table can be found at https://wcrp-cmip.org/mips/scenariomip/ and below. The updated or new scenarios are highlighted in bold.

| Scenario | Scenario extension | Primary emission or temperature design criteria |
| -- | -- | -- |
| High (H) | H-ext | Emissions   as high as plausible consistent with climate policy rollback |
| **High Low (HL)** | HL-ext | High   emissions until second half of the century, followed by rapid decline to net   zero CO2 in 2100 |
| Medium (M) | M-ext | Emissions   consistent with current policies frozen as of 2025 |
| Medium Low   (ML) | ML-ext | Medium   emissions until 2040 followed by gradual decline to net zero CO2 in 2100 |
| Low (L) | L-ext | Emissions   consistent with staying likely below 2C and not returning to 1.5C before end   of the century |
| Very Low   (VL)   **(Formerly Very Low Low Overshoot;   VLLO)** | VL-ext | Emissions   consistent with limiting warming to 1.5C at the end of the century with   overshoot as low as plausible |
| Low to   Negative (LN)   **(Formerly Very Low High Overshoot;   VLHO)** | LN-ext | Emissions   consistent with limiting warming to 1.5C at end of the century with high   overshoot compared to the VL scenario. |

Following the H and VL scenario forcings delivery, the CMIP Panel has decided that M and HL will be next in the running order.

**Status of outstanding datasets**
_Land use_
Preparation of the final H and VL land use scenario forcing datasets is nearing completion and we are anticipating publication by end of February.

_Ozone concentrations and nitrogen deposition_
Due to delays in the dependent datasets, the delivery of H and VL ozone and nitrogen deposition scenario datasets is now estimated for 10 March.

_Aerosol optical properties/MACv2-SP_
The expected date for publication for H and VL aerosol plumes scenarios is end of February.

_Future extensions_
The timeline for future extensions will be confirmed in the coming weeks following delivery of the land use data.

**Impact of delays on downstream activities**
During November 2025, modelling centres completed a survey indicating likely initiation and delivery of CMIP7 DECK and Assessment Fast Track data. Around 14 centres responded that they were intending to provide piControl, historical, and H and VL scenario data by 1 July 2026 to support downstream activities including ISIMIP, CORDEX and ISMIP7. ISIMIP has recently strongly emphasised their preference to receive historical simulation data as soon as possible and scenario data ideally by May/June at the latest to allow for their contribution to AR7.

**Where to ask questions and raise issues about the forcing datasets**
These discussions are all being [captured on the input4MIPs GitHub](https://github.com/PCMDI/input4MIPs_CVs/discussions). Issues related to any datasets can also be raised here https://github.com/PCMDI/input4MIPs_CVs/issues. Please go to these pages to read and engage in any discussions. The page has search functionality so you can find what you need.


---

## 21st December 2025
### Essential Model Documentation (EMD) spreadsheet

Dear Modelling Centres,

Please find attached the Essential Model Documentation (EMD) v1.0 Excel template for documenting your model configuration. You can also access the spreadsheet at [https://cloud.ipsl.fr/index.php/s/jXpfnJba2w6NH9W](https://cloud.ipsl.fr/index.php/s/jXpfnJba2w6NH9W)

### What is the EMD Template?

The Essential Model Documentation (EMD) is a standardized format for documenting Earth System Model configurations for CMIP7 and other international modelling projects. This Excel template captures:

- **Top-level model information** including references to publications
- **Model components** (atmosphere, ocean, sea ice, land surface, etc.)
- **Horizontal grid structures** with full support for staggered grids (Arakawa arrangements)
- **Vertical grid specifications** with coordinate types and layer information
- **Controlled vocabularies** ensuring consistency across modelling centres

The EMD v1.0 specification is available at: [https://zenodo.org/records/17853724](https://zenodo.org/records/17853724)

### How to Use This Template

1. **Start with the COMPONENT_SELECTOR sheet**
    - Use the Yes/No dropdowns to indicate which components are Dynamic, Prescribed, or Omitted in your model

2. **Fill in the Top-Level Model sheet**
    - Document your model's overall properties
    - Add reference IDs that point to publications (you'll define these in the References sheet)

3. **Add all references in the References sheet**
    - Each reference needs a unique ID (e.g., REF001), citation, and DOI
    - These reference IDs will be used throughout the template

4. **Define your grids** (hierarchical 2-step process):
    - **HGrid_ComputationalGrid**: Define each computational grid with its arrangement (e.g., arakawa_c)
    - **HGrid_Subgrids**: For each computational grid, define subgrids specifying which variables (mass, x_velocity, y_velocity) are at which locations
    - **Vertical Grid**: Define vertical coordinate structure (all measurements in metres)

5. **Document each dynamic component in Model Components sheet**
    - Link each component to its horizontal and vertical grids using the Grid IDs you defined

6. **Use the CV_* sheets as reference**
    - These tabs contain controlled vocabulary values with exact descriptions from the EMD specification
    - Each CV tab includes the EMD section number and a link to the full specification

### About This Template and Model Registration

This Excel file is a helper tool to facilitate registering your model documentation.

A web-based registration form will be available at some point in the future. However, the web form is currently difficult to fill out by multiple people asynchronously, which is often necessary given that model documentation requires input from different experts across your team.

This Excel template solves this problem by:

- Allowing easy sharing among team members who each know different aspects of the model
- Enabling collaborative editing and review before final submission
- Providing offline access and version control

If you would like to work on this template online, please contact [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int) who  can provide an accessible, editable link (e.g., via cloud storage) that can be shared with the various people at your modelling centre who have knowledge about different components of your model.

### If you are planning to publish CMIP7 Assessment Fast Track data before March 2026
Once your Excel sheet is completed, please:

1. Let us know if you would prefer an online collaborative link 
2. Save your filled template in the format “EMD_Modelling-centre-name.xls”
3. Return the completed Excel file to [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int) 
4. Contact us if you have any questions or encounter any issues

We will inform you once the web-based form is ready for submissions for those planning to publish later in 2026.

### Support

If you need assistance:

- Refer to the EMD specification: [https://zenodo.org/records/17853724](https://zenodo.org/records/17853724)
- Each sheet includes detailed instructions and examples
- Contact [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int) who will forward your query to relevant member of the EMD or CVs Task Teams for questions

Best regards,

CMIP IPO (on behalf of the CMIP Model Documentation and Controlled Vocabularies Task Teams)


---

## 19th December 2025
### Data Request v1.2.2.3
Dear CMIP community,
 
We are pleased announce that we have released [v1.2.2.3 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-3/) today. This patch release provides technical updates to the variables from the v1.2.2.2. 
 
The key components of the Data Request that you can access from today are:

1. [v1.2.2.3 release webpage and release notes](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-3/)
2. [The online database (hosted on Airtable)](https://airtable.com/app2jDtttIhxC5fx7/shrAlTC2M6rDigwAr/),
3. [Database guidance pages (hosted on ScribeHow)](https://scribehow.com/page/Guide_to_using_the_CMIP7_Data_Request_Airtable__yXqZ0o-2TjuMKvKf-vQ7mg)
4. [Data Request software package (API, hosted on GitHub)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software)
5. [Data Request online viewer](https://cmip-data-request.github.io/cmip7-dreq-webview/)

The [Data Request Task Team’s Technical Implementation Subgroup (DR-TISG)](https://wcrp-cmip.org/cmip7-task-teams/data-request/#working_groups) have created Python code to allow users to interact with the CMIP7 Data Request. It provides an API and scripts that can produce lists of the variables requested for each CMIP7 experiment, information about the requested variables, and in general will support different ways of querying and utilising the information in the data request. The API is now available, though updates to improve functionality will continue.

If you would like more information about the new structure of the Data Request for CMIP7, or some background information about how the Data Request was developed, you can find this on the [CMIP7 Data Request webpage](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/). 

This release would not have been possible without the immense amount of work contributed by the [Thematic Author Team](https://airtable.com/appVPW6XAZfbOZjYM/shrH4w1SMsaSGOO7F/tbl2CCJzaUWak8XBf) members and the [Data Request Task Team](https://wcrp-cmip.org/cmip7-task-teams/data-request/) and [Controlled Vocabularies Task Team](https://wcrp-cmip.org/cmip7-task-teams/cvs/).  

Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## 8th December 2025

### Updates from the WIP

* Following the infrastructure drop-in sessions in November updates have been made to the 
  [CMIP7 guidance for modellers webpages](CMIP7/Guidance_for_modellers.md). These include:
    * Information on repacking netCDF files that are to be published to CMIP7 has been added, and the cmip7repack tool is available for testing. 
      Note that repacking will be **required** for publishing data to ESGF. Questions and queries are welcome via the [cmip7repack github repository](https://github.com/NCAS-CMS/cmip7_repack).
    * There has been a change to the guidance on QC tools, with a IOOS/compliance-checker plugin replacing a fork of the compliance checker code.
* QA/QC: early testing is possible, see details in the 
  [guidance for modellers pages](CMIP7/Guidance_for_modellers.md#7-software-for-checking-output). 
  Users should note that:
    * Checks for CMIP6 and CORDEX-CMIP6 data are implemented, while CMIP7 checks are being finalized.
    * Some checks will be required by the ESGF publisher, but data producers can also choose to run a heavier set of checks, 
      where the data arrays within files are examined, to ensure compliance with REF standards.
    * Further guidance will be provided regardi the CMIP7 QC checks in the coming weeks.
* Updates are planned to CMOR to ensure full compliance with the CMIP7 data standards (v3.13 requires a few minor changes) along with 
  optimisations to the internal structure of files being produced.  The Controlled Vocabularly (CV) file needed by CMOR is available for testing   and further updates will be made available via [github](https://github.com/WCRP-CMIP/cmip7-cmor-tables/).
* A new Data Request release (v1.2.2.3) is expected before Christmas, with a very limited set of necessary changes, and  updated CMOR tables will 
  be made available shortly after its release. Release notes will specify what has changed in the Data Request since the last patch release 
  (v.1.2.2.2).
* To register a model for inclusion in CMIP7 the Essential Model Documentation (EMD) must be provided. The registration form, and associated 
  process, will be completed early in the new year, but to allow groups to collect and prepare the information needed to complete the form on github 
  a spreadsheet will be made available. Note that this spreadsheet cannot be used for submission of the EMD — completion of the github form *will be
  required*.

### ESGF updates

#### Core Architecture

For the ESGF-NG (Next Generation) architecture, load testing has been successfully completed through a series of structured Data Challenges. 
Since no CMIP7 data are yet available for publishing, production dates for the completion of the core architecture have been pushed out to 
the end of December 2025 for “friendly project” collections and to the end of January 2026 for all projects. 
The bulk of the Core Architecture team effort has transitioned to testing and integration, including coordinating republication of CMIP6 and 
CMIP6Plus data, collaborating with the Rapid Evaluation Framework (REF) delivery team, and several data discovery and access applications that 
are being made compatible with ESGF-NG’s new search and publishing interfaces based on STAC. 
The STAC extensions for the CMIP6 and CMIP7 collections are in final stages of development by the CVs Task Team and the esgvoc developers.

#### Publisher

Work is underway to update ESGF’s client publishing suite - *esgpublish*, and dependent on tools (e.g., *esgdrs* and *esgmapfile*) in order to
support ESGF-NG’s new STAC interfaces. 
The suite is expected to be completed by the end of the calendar year (2025), and testing will involve republication of CMIP6 and CMIP6Plus 
data and publication of CORDEX-CMIP6. 
It is expected to be available for production use for CMIP7 Assessment Fast Track data by February 2026.

#### Documentation

Starting with existing documentation for using, operating, and developing ESGF infrastructure, new documentation will be produced for the ESGF 
Next Generation architecture. 
Developers for software components will be asked to create documentation for users, node operators, and other developers that will be published on 
a new ESGF website designed to serve these audiences. A prototype of the website structure has been created, and it will soon be available with 
limited content, while access to existing site content will be maintained in an archival fashion.

### Accessing CMIP7 relevant information sources

To ensure that modelling groups are able to access all services relevant to CMIP7 activities a list of domain names is being put together 
[here](CMIP7/Domain_names.md). 
This will initially include domain names for ESGF, the errata service and services relevant to the REF, but others will be added as they are collected.

----

## 29th October 2025

### CMIP7 DECK historical forcings
The full set of CMIP7 DECK historical forcings are now available and can be accessed [here](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/) and below:

1. [Anthropogenic short-lived climate forcer (SLCF) and CO<sub>2</sub> emissions](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/)
2. [Open biomass burning emissions](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/open-biomass-burning-emissions/)
3. [Land use](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/land-use/)
4. [Greenhouse gas concentrations](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/greenhouse-gas-concentrations/)
5. [CO<sub>2</sub> isotopes](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/co2-isotopes/)
6. [Stratospheric volcanic SO<sub>2</sub> emissions and aerosol optical properties](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/stratospheric-volcanic-so2-emissions-aod/)
7. [Ozone concentrations](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/ozone/)
8. [Nitrogen deposition](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/)
9. [Solar](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/solar/)
10. [AMIP sea-surface temperature and sea-ice boundary forcing](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/amip-sst-sea-ice-boundary-forcing/)
11. [Aerosol optical properties/MACv2-SP](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/aerosol-optical-properties-macv2-sp/)
12. [Population density](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/population/)

Please continue to ask questions and engage in discussions at the [input4MIPs Github discussions](https://github.com/PCMDI/input4MIPs_CVs/discussions) and find all information relevant to CMIP7 Forcing datasets at https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-forcing-datasets/

### CMIP7 scenarios update and forcings development
**Scenarios update**
Responding to comments received during open community review of van Vuuren et al  (2025) the ScenarioMIP Scientific Steering Committee and Advisory Group have updated some of the CMIP7 scenario names. Very Low Low Overshoot (VLLO) becomes Very Low (VL) and Very Low High Overshoot (VLHO) becomes Low to Negative (LN).  A High-Low (HL) scenario that follows the high scenario until rapid mitigation begins around 2050 has also been added. An updated version of [van Vuuren et al (2025)](https://egusphere.copernicus.org/preprints/2025/egusphere-2024-3765/) is expected to be available very soon.

**CMIP7 Scenario forcing development**
A number of preliminary scenario forcing datasets have already been made available via ESGF (see here for more information and links to the data) and are ready for testing by any interested modelling centres or data analysts. We encourage users to test the available datasets and provide feedback via input4MIPs Github discussions as soon as possible to refine the final scenario forcing development.

A small number of the scenario forcings (land use, ozone and nitrogen deposition) cannot produce all seven scenarios at the same time. Therefore, a scenario running order has been developed in close collaboration with ScenarioMIP and downstream activities such as ISIMIP, ISMIP7 and CORDEX, who require scenario data by July 2026 to facilitate their contribution to AR7. As outlined in Dunne et al. (2025) the CMIP Panel strongly encourages modelling centres to follow a running order, first running the  H and VL scenario simulations, for which scenario forcings will be delivered by January 2026. Within the survey, accompanying this update, we are requesting feedback to support further guidance on the running order of the remaining scenarios up to 2100 and extensions out to 2300/2500.

| Scenario | Scenario extension | Based on SSP |
| --- | --- | --- |
| High (H)* | H-ext | SSP3 |
| Very Low (VL)* | VL-ext | SSP1 |
| High Low (HL) | HL-ext | SSP5 |
| Medium (M) | M-ext | SSP2 |
| Medium Low (ML) | ML-ext | SSP2 |
| Low (L) | L-ext | SSP2 |
| Low to Negative (LN) | LN-ext | SSP2| 

Note: H and VL will be made available first to allow the
chemistry-climate models to be initiated.

### Rapid Evaluation Framework
The Rapid Evaluation Framework (REF) provides diagnostics to characterise climate model performance and highlight model spread, diversity and differences. These results may help researchers identify models suitable for specific applications but should not be interpreted as identifying “good” or “bad” models. This version 1 release of the REF serves as a starting point for deeper exploration and investigation into CMIP6 and CMIP6Plus model output. This version was launched at the ESM2025 Final General Assembly on the 07 October 2025. You can access it through [https://dashboard.climate-ref.org/](http://dashboard.climate-ref.org/). A tour of the dashboard is available [here](https://www.youtube.com/watch?v=bK6S_ilf6H8). The containerised version installation is available here: [https://climate-ref.readthedocs.io/](https://api.climate-ref.org/)


The Climate REF Dashboard provides multiple interfaces for accessing evaluation results:
    
- [Data Explorer](https://dashboard.climate-ref.org/explorer/themes): Interactive interface for querying and visualizing model evaluation results. Users can select specific models, variables, and experiments for detailed analysis.
- [Diagnostic Browser](https://dashboard.climate-ref.org/diagnostics): Pre-computed evaluation metrics organized by model component and diagnostic type. Results include statistical summaries, spatial maps, and time series comparisons.

Comprehensive documentation is available at [climate-ref.readthedocs.io](https://climate-ref.readthedocs.io/en/latest/), including:
    
- Technical specifications
- Diagnostic descriptions and equations
- API documentation for programmatic access
- Example workflows and use cases

We are keen to hear from modelling centres who would be interested in running the containerised version of the REF prior to publication. Sharing early simulation  data and prioritizing variables listed in Table B1 (p27) of the[ REF documentation paper](https://egusphere.copernicus.org/preprints/2025/egusphere-2025-2685/), will greatly  support the development of the CMIP7 ready REF to be launched at the CMIP Community Workshop in March 2026. Those who have already indicated interest will be contacted individually with further detail very soon.  We would also like to highlight the [CMIP7 Data Request REF Opportunity](https://airtable.com/app2jDtttIhxC5fx7/shrAlTC2M6rDigwAr/tbljoSaMlK7m0DunX/viw0evRBr0vqp658c/recpCG10UEZxH22BR).

If you have any feedback, ideas or questions please raise an issue on the [Climate-REF Github](https://github.com/Climate-REF/climate-ref/issues).

### CMIP7 Infrastructure
Final development of the key parts of the CMIP7 infrastructure is nearing completion including the Controlled Vocabularies (CVs), Essential Model Documentation (EMD) and testing of the Earth System Grid Next Generation (ESGF-NG) to facilitate initiation of simulations and CMIP7 data publication before the end of 2025. 
To find out more about CMIP7 infrastructure, and what has changed from CMIP6, please register to attend one of two drop-in sessions (to accommodate all time zones):

* [Wednesday 5 November, 08:00-09:00 UTC](https://wcrp-cmip.org/event/cmip7-infrastructure-dropin-5nov/)
* [Thursday 6 November, 17:00-18:00 UTC](https://wcrp-cmip.org/event/cmip7-infrastructure-dropin-6nov/)

**Data Request**
The latest release of the CMIP7 Data Request is available [here](https://wcrp-cmip.org/cmip7-data-request-latest). If you identify any missing variables or technical problems, please raise an issue on the [CMIP7 Data Request Harmonised Public Consultation Github](https://github.com/CMIP-Data-Request/Harmonised-Public-Consultation/issues).

**Energy Consumption and Carbon Footprint**
The [Energy Consumption and Carbon Footprint Task Team](https://wcrp-cmip.org/cmip7-task-teams/energy-consumption/) would like to ask all modelling centres participating in CMIP7 AFT and MIPs to report energy consumption, which enables the estimation of the carbon footprint associated with running climate model experiments. The proposed protocol is based on CPMIP and consists of three Tiers of questions:  

* Tier 1 (Mandatory) metrics including platform name, emission factor, energy mix, power usage effectiveness, experiment type, simulated years, core hours, data usage etc., to facilitate comparison across institutions and HPC platforms. 
* Tier 2 (Recommended) metrics providing information to analyse and interpret Tier 1 results, including model configuration and performance indicators.
* Tier 3 (Optional) metrics offering a deeper understanding of model and system behaviour through more detailed performance indicators, to identify bottlenecks and improve cross-platform comparability.

A [draft guideline document](https://zenodo.org/records/17464967) is available with further information and instructions on how the Task Team would like data to be collected. We welcome your feedback on this proposal through the relevant questions in the survey.

### WGCM Forum
The Working Group on Coupled Modelling (WGCM) would like to invite you to join the WGCM Forum: Frontiers in Earth System Modelling. This new initiative will bring together modelling centres from across the global climate science community, providing a dedicated platform to discuss ongoing challenges, technical practices and future developments. The forum will be organised as an annual activity, bringing together model developers, researchers and scientists to discuss common issues in a flexible environment. It will enable smaller and emerging modelling centres to engage with the wider community and for established groups to share their best practices. The WGCM Forum launch will take place during the CMIP Community Workshop in Kyoto. To be a part of this initiative, please let us know the contact information for representatives from your modelling group using [this form](https://airtable.com/appN9rDiTadg9smxM/pagxZUeGqCcgghAax/form). Further information on the launch can be found [here](https://www.wcrp-esmo.org/calendar/wgcm-forum-launch), or by contacting the ESMO IPO at [ipo@wcrp-esmo.org](mailto:ipo@wcrp-esmo.org?subject=WGCM%20Forum).

### Publications
The [CMIP7 Geoscientific Model Development Special Issue](https://gmd.copernicus.org/articles/special_issue1315.html) now has fifteen papers available including the highlight paper:
[An evolving Coupled Model Intercomparison Project phase 7 (CMIP7) and Fast Track in support of future climate assessment (Dunne et al., 2025)](https://gmd.copernicus.org/articles/18/6671/2025/gmd-18-6671-2025.pdf)

Other recent publications of note include:

*	[Climate models need more frequent releases of input data — here’s how to do it (Naik et al, 2025)](https://rdcu.be/eCsz2)
*	[Towards provision of regularly updated climate data from the Coupled Model Intercomparison Project (Hewitt et al., 2025)](https://journals.plos.org/climate/article?id=10.1371/journal.pclm.0000708)

[October-2025_Modelling-centre-update_CMIP.pdf](https://github.com/user-attachments/files/25295255/October-2025_Modelling-centre-update_CMIP.pdf)

---

## 29th September 2025
### Data Request v1.2.2.1
Dear CMIP community,
 
We are pleased announce that we released [v1.2.2.1 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-1/) on Friday. This patch release provides technical updates to the variables from the v1.2.2. 
 
The key components of the Data Request that you can access from today are:

1. [v1.2.2.1 release webpage and release notes](https://wcrp-cmip.org/cmip7-data-request-v1-2-2-1/)
2. [The online database (hosted on Airtable)](https://bit.ly/CMIP7-DReq-v1_2_2_1),
3. [Database guidance pages (hosted on ScribeHow)](https://bit.ly/CMIP7-DReq-guidance)
4. [Data Request software package (API, hosted on GitHub)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software)

The [Data Request Task Team’s Technical Implementation Subgroup (DR-TISG)](https://wcrp-cmip.org/cmip7-task-teams/data-request/#working_groups) have created Python code to allow users to interact with the CMIP7 Data Request. It provides an API and scripts that can produce lists of the variables requested for each CMIP7 experiment, information about the requested variables, and in general will support different ways of querying and utilising the information in the data request. The API is now available, though updates to improve functionality will continue.

If you would like more information about the new structure of the Data Request for CMIP7, or some background information about how the Data Request was developed, you can find this on the [CMIP7 Data Request webpage](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/). 

This release would not have been possible without the immense amount of work contributed by the [Thematic Author Team](https://airtable.com/appVPW6XAZfbOZjYM/shrH4w1SMsaSGOO7F) members and the [Data Request Task Team](https://wcrp-cmip.org/cmip7-task-teams/data-request/) and [Controlled Vocabularies Task Team](https://wcrp-cmip.org/cmip7-task-teams/cvs/).  

Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## 25th July 2025
### Data Request v1.2.2

Dear CMIP community,
 
We are pleased to release [v1.2.2 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-2-2/). Today's release provides technical updates to the variables from the v1.2.1, release plus includes an early version of the branded variable names, which are new for CMIP7. 
 
The key components of the Data Request that you can access from today are:

1. [The online database (hosted on Airtable)](https://bit.ly/CMIP7-DReq-v1_2_2),
2. [Database guidance pages (hosted on ScribeHow)](https://bit.ly/CMIP7-DReq-guidance)
3. [v1.2.2 release webpage and release notes](https://wcrp-cmip.org/cmip7-data-request-v1-2-2/)
4. [Data Request software package (API, hosted on GitHub)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software)

Included in the v1.2.2 are the Branded Variable Names – the new way of naming variables which is being implemented for CMIP7. Please note that we anticipate an additional release v1.2.3 in late Summer/early Autumn, providing minor technical updates to the variables, mostly confined to the cell methods and dimensions. This release will also update a small number of the branded variable names. To reassure data producers, out of the 1991 variables in the v1.2.2 request, 123 have provisional names which are subject to change. The remaining names can be considered mostly stable, allowing modelling centres starting to use the Data Request to configure their workflows. The 123 provisional names are further split into two categories – ‘likely accepted’ (100 variables) and ‘requires discussion’ (23 variables). Variables names in the latter category are the least stable, however we encourage all data producers to check for name updates for all 123 provisional names in the forthcoming v1.2.3 release.

The [Data Request Task Team’s Technical Implementation Subgroup (DR-TISG)](https://wcrp-cmip.org/cmip7-task-teams/data-request/#working_groups) have created Python code to allow users to interact with the CMIP7 Data Request. It provides an API and scripts that can produce lists of the variables requested for each CMIP7 experiment, information about the requested variables, and in general will support different ways of querying and utilising the information in the data request. The API is now available, though a new update of the API will be released roughly two weeks following this content release. This separation of content and software timelines is important for managing Task Team and IPO workloads and allows the TISG to fix any issues in the code following the content release.

If you would like more information about the new structure of the Data Request for CMIP7, or some background information about how the Data Request was developed, you can find this on the [CMIP7 Data Request webpage](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/). 

This release would not have been possible without the immense amount of work contributed by the [Thematic Author Team](https://airtable.com/appVPW6XAZfbOZjYM/shrH4w1SMsaSGOO7F) members and the [Data Request Task Team](https://wcrp-cmip.org/cmip7-task-teams/data-request/) and [Controlled Vocabularies Task Team](https://wcrp-cmip.org/cmip7-task-teams/cvs/).  

Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## June 2025
### Data Request update
Dear CMIP modelling centres,

As we approach a stable Data Request for the CMIP7 Assessment Fast Track (AFT), the Data Request and Controlled Vocabularies are working hard to finalise the metadata for the variables requested.

As you may have seen, we have released a number of versions of the request so far, with the latest release (v1.2.1) being available since 26th April 2025. This release provided some minor technical updates to variable metadata from the v1.2 release to improve consistency across the CMIP data archive. A further minor update (v1.2.2) is currently planned in next three weeks.

While the CMIP Panel have currently agreed this will be the final version of the Data Request for the AFT, we anticipate that, as centres start to implement the request, additional issues will arise and may require an update of the content. Further, the Controlled Vocabularies Task Team are currently undertaking a technical review of the variables to identify any issues in the request which might impact the data infrastructure.

As we approach this new phase of the request, we want to understand the impact of potential future changes on different modelling centre’s workflows. We have been made aware that changes to the following fields post model configuration could result in significant disruption and a need to reconfigure the model:
• Variable names (i.e. the name which will be saved in the CMIP7 archive, in CMIP7 this will be the ‘branded name’. More details on the branded naming will be released very soon.)
• Standard name (excluding the assignment of new names)
• Dimensions
• Cell Methods
• Positive (up, down or none)
Other centres have indicated that changes in these fields will not be particularly disruptive , as they will be fixed during the ‘data rewriting’ stage of data production (e.g. during CMORisation). Other centres write during production and so will not be able to change any fields once production has started.

Therefore, we are trying figure out the extent this might affect your centre, and if these are breaking changes or can be fixed post-processing (e.g. during CMORisation).To understand the impact on different centre’s workflows, please could you complete this short survey? We estimate the survey will take 10-15 minutes to complete.

DEADLINE: 08:00 UTC, 30th June 2025

Apologies for the tight timeline. As we know many centres are starting/have started configuring their model, we need to gather this information as quickly as possible.

---

## 29th May 2025

### Update to stratospheric volcanic aerosol forcing and resulting impact on ozone concentration and nitrogen deposition dataset delivery
 
Following the release of the [UOEXETER-CMIP-2-0-0 Stratospheric volcanic SO2 emissions and aerosol optical properties dataset](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/stratospheric-volcanic-so2-emissions-aod/) in January 2025, feedback from modelling centres via the [Github discussion](https://github.com/PCMDI/input4MIPs_CVs/discussions/175) identified an issue with NaN values affecting mostly high altitude or lowermost stratospheric extratropical regions after Pinatubo. Further questions were raised at the VolImpact workshop in April 2025 regarding Agung 1963 forcing being too latitudinally symmetric in v2.0.0 instead of mostly in the southern hemisphere and how this may affect simulated climate response.
 
Updating the dataset to resolve these issues affects the piControl climatology and will require reinitiation of the simulations that are producing the ozone forcing datasets. As a result, there will be around a two-week delay in delivery of the CMIP7 ozone concentration and nitrogen deposition datasets. The CMIP Forcings Task Team co-leads and CMIP Panel co-chairs carefully considered the implications of this delay but concluded that addressing the issues, particularly given the community feedback, and ensuring consistency was paramount.
 
In response to feedback,  the stratospheric volcanic SO2 emissions and aerosol optical properties dataset has been updated, and will be available on the ESGF soon - if you have an urgent need to access the updated dataset please contact [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int) . The new estimated delivery of the CMIP7 ozone and nitrogen deposition datasets are: piControl dataset by end of June 2025 and historical datasets by end of August 2025.
 
We are aware that updates and delays are disruptive to the workflows of the modelling centres/groups seeking to deliver to the CMIP Assessment Fast Track and therefore no further updates will be made, only retractions as agreed by the CMIP Panel.
 
### Development of new population dataset for CMIP7
 
As ESMs are moving towards modelling fires interactively, thereby simulating the feedbacks on both terrestrial vegetation, carbon cycle as well as atmospheric composition. This presents some new forcing data requirements including population density data required for fire ignitions (see details in [this presentation](https://wcrp-cmip.org/wp-content/uploads/2024/10/S5_JMulcahy.pdf)).
In response to this need, a dataset will be created by collaboration of the [COMPASS](https://compass-climate.eu/) and [WorldPop](https://www.worldpop.org/) projects. It is based on the approach of merging exposure dataset described in [this document](https://compass-climate.eu/Public%20Deliverables/D3.1_Exposure%20datasets%20at%20multiple%20scales.pdf), but with the main change being the inclusion of the new WorldPop dataset. Gridded population at resolutions of 1 km or lower (such as 0.5 degree for ESMs) will utilize WorldPop gridded data for 2015-2100, with extrapolation back to 1975 with Global Human Settlement Layer (GHSL) and back to 1850 with History database of the Global Environment (HYDE; main source of data so far). As the gridded data comes in 5- or 10-year resolution, it will be interpolated. Then, the gridded data will be adjusted to annual timeseries at country level using a new compilation of historical data from project COMPASS for 1850-2023 (near-equal to UN World Population Prospects for 1950-2023) and then will follow the SSP database, specifically the upcoming SSP v3.2 data which will also be used in ScenarioMIP. The graph below schematically shows how the data is combined.
 
The change in the dataset is proposed to improve quality of both gridded and national data compared to HYDE and increase available resolution for impact data. Validation for Europe has shown that WorldPop and GHSL reduce the error in population distribution (measured by average error per grid cell) by more than half. At a 0.5 degree resolution, the average difference in grid-cell population compared to HYDE would be about 20%. The importance of population data quality and resolution is much larger for impact models, therefore a switch to a new data source already for ESMs is beneficial. The change will not introduce a major discrepancy in land use as it has limited relation to population data after 1960 in HYDE, while pre-1960 population trends are largely preserved (with limited exceptions to improve data accuracy).
We are currently awaiting final version of SSP v3.2 and WorldPop gridded population projections. The historical period will be provided first relatively soon, and SSP-based projections by end of June 2025.


---


## 27th April 2025
### Data Request v1.2.1

Dear CMIP community,
 
We are pleased to release v1.2.1 of the [CMIP7 Data Request](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/). Today's release provides a few technical updates to the variables from the v1.2 release plus includes an early version of the branded variable names, which are new for CMIP7. No new variables have been added.
 
The key components of the Data Request that you can access from today are:

1. [The online database (hosted on Airtable)](https://bit.ly/CMIP7-DReq-v1_2_1),
2. [Database guidance pages (hosted on ScribeHow)](https://bit.ly/CMIP7-DReq-guidance)
3. [v1.2.1 release webpage and guidance notes](https://wcrp-cmip.org/cmip7-data-request-v1-2-1/)
4. [Data Request software package (API, hosted on GitHub)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software)

Please note that we anticipate one final additional release in late Spring/early Summer, providing minor technical updates to the variables, mostly confined to the cell methods. However, this release does not prevent modelling centres starting to use the Data Request to configure their workflows.

The [Data Request Task Team’s Technical Implementation Subgroup (DR-TISG)](https://wcrp-cmip.org/cmip7-task-teams/data-request/#working_groups) have created Python code to allow users to interact with the CMIP7 Data Request. It will provide an API and scripts that can produce lists of the variables requested for each CMIP7 experiment, information about the requested variables, and in general will support different ways of querying and utilising the information in the data request. The v1.2beta release of the API is now available, providing significant functionality advancements since v1.0. The next release (v1.2) of the API will be released roughly two weeks following this content release. This separation of content and software timelines is important for managing Task Team and IPO workloads and allows the TISG to fix any issues in the code following the content release.

If you would like more information about the new structure of the Data Request for CMIP7, or some background information about how the Data Request was developed, you can find this on the [CMIP7 Data Request webpage](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/). 

This release would not have been possible without the immense amount of work contributed by the [Thematic Author Team](https://airtable.com/appVPW6XAZfbOZjYM/shrH4w1SMsaSGOO7F) members and the [Data Request Task Team](https://wcrp-cmip.org/cmip7-task-teams/data-request/).  

CMIP7 Data Request v1.2 launch session

The Data Request Task Team are holding a virtual launch event following the [Data Request v1.2 release.](https://wcrp-cmip.org/event/data-request-v1-0-launch-1/) The event is aimed at MIPs and Modelling Centres, though anyone from the CMIP Community is invited to register.

During the session, the Task Team and thematic author team representatives will present an overview of the request, including descriptions of the changes in structure since CMIP6, an overview of the information and tools available to you, and an update on the CMIP7 Data Request software package. There will be opportunities for questions and discussion throughout the session.

Please note, this event is being repeated across two sessions to enable participation from colleagues working in different time zones. You only need to attend one of the two meetings.

Register for Session 1: [Monday 19th May, 15:00-16:00 UTC](https://wcrp-cmip.org/event/data-request-v1-2-launch-session-1/)

Register for Session 2: [Tuesday 20th May, 07:00-08:00 UTC](https://wcrp-cmip.org/event/data-request-v1-2-launch-session-2/)

Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## 22nd April 2025
### Data Request v1.2.1 in preparation

Dear Modelling centres,
 
We are currently preparing a technical update to the Data Request, as outlined in the [v1.2 release notes](https://wcrp-cmip.org/cmip7-data-request-v1-2/). This release will be the v1.2.1 and should be available on Friday 25th April.
 
The vast majority of updates will be technical, however we have had a small number of variable updates flagged to us which would have a larger impact. This is primarily related to the units for area_fraction variables.
 
We want to understand the impact making this change would have, so if any centres are already committed to using/implementing the v1.2 request, please respond to this email to let the IPO know. We can then discuss the impacts of such changes to inform our decision on whether the change is recommended or not. We will be freezing the v1.2.1 content on Thursday (European) morning, ready for a release on Friday. Therefore if this change would impact your centre we request you let us know as soon as possible, before Thursday.
 
Best wishes,
CMIP IPO

---


## 15th April 2025

### IMPORTANT: Errors in Table 1 of Dunne et al, 2025

We are aware that some of you are already following the [An evolving Coupled Model Intercomparison Project phase 7 (CMIP7) and Fast Track in support of future climate assessment](https://egusphere.copernicus.org/preprints/2024/egusphere-2024-3874/) preprint Table 1. Some errors have been found regarding the volcanic and solar forcing entries, which will be corrected for final submission, and are **highlighted in bold** below:


| Experiment short name | Experiment description | Anthropogenic Forcing | Volcanic Forcing | Solar Forcing | Start Year | End Year | Main purpose |
| --- | --- | --- | --- | --- | --- | --- | --- |
| amip | Atmosphere with SSTs and SICs prescribed | Time-varying | Time-varying | Time-varying | 1979 | 2021 | Evaluation, SST/sea ice forced variability |
| piControl and/or esm-piControl | Coupled atmosphere-ocean pre-industrial control | All 1850, CO2 prescribed concentration or zero emissions | Fixed mean radiative forcing matching historical simulation (i.e. 1850–2021 mean) | Fixed mean value matching first two solar cycles of the historical simulation (i.e. 1850–1873 mean) | 1 | 400+ | Evaluation, unforced variability |
| abrupt-4xCO2 | CO2 prescribed to 4 times preindustrial | Same as piControl except CO2 concentration prescribed to 4 times piControl | Same as piControl | Same as piControl | 1 (branching from year 101 or later of piControl) | **300+ (1000)** | Equilibrium climate sensitivity, feedback, fast responses |
| 1pctCO2 | CO2 prescribed to increase at 1% yr-1 | Same as piControl except CO2 prescribed to increase at 1% yr-1 | **Same as piControl** | **Same as piControl** | 1 (branching from year 101 or later of piControl) | 150 | Transient climate sensitivity |
| historical and/or esm-hist | Simulation of the recent past | All time varying, CO2 prescribed concentration or emission | **Time varying** | **Time varying** | 1850 | 2021 | Evaluation |
| piClim-Control (amip) | Preindustrial conditions including SST and SIC prescribed | All 1850, CO2 prescribed concentration | Same as piControl | Same as piControl | 1 | 30 | Baseline for model-specific effective radiative forcing (ERF) calculations |
| piClim-anthro (amip) | As piClim-Control  except present-day anthropogenic forcing | All 2021, CO2 prescribed concentration | Same as piControl | Same as piControl | 1 | 30 | Quantify present-day total anthropogenic ERF |
| piClim-4xCO2 (amip) | As piClim-Control  except CO2 concentrations set to 4 times preindustrial | All 1850 except CO2 prescribed at 4 times preindustrial concentration | Same as piControl | Same as piControl | 1 | 30 | Quantify ERF of 4 × CO2 |

The CMIP Panel, WIP and relevant TTs are working on a dynamic format for the experiment specifications to ensure everyone can access the most up to date information rather than referring to a static paper going forwards. In the meantime, for forcings information and descriptions, we strongly recommend referring to the information/documentation found at https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-forcing-datasets/ linking to the dataset overviews at https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/


---

## 4th April 2025
### Model output technical updates

Dear Modelling Centre technical leads,
 
The WGCM Infrastructure Panel (WIP) have prepared a short update (attached) outlining some upcoming technical changes in the CMIP7 data requirements, mainly regarding model output preparation. Each change from CMIP6 practices has been carefully considered by the WIP and associated task teams, and while modelling groups will need to adapt their data preparation procedures to the changes, we believe that the effort required will not be onerous. 
 
If you have any questions or feedback or this email has come to the wrong contact at your centre, please email [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int)

Best wishes,
 
CMIP IPO (on behalf of WIP)

[2025-04-04_CMIP7-Infrastructure-update.pdf](https://github.com/user-attachments/files/25296271/2025-04-04_CMIP7-Infrastructure-update.pdf)

---

## 1st April 2025 
### Data Request v1.2
Dear CMIP community,
 
We are pleased to release [v1.2 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-2/). Today's release finalises the content requested in the CMIP AR7 Fast Track Data Request.
The key components of the Data Request that you can access from today are:

1. [The online database (hosted on Airtable)](https://bit.ly/CMIP7-DReq-v1_2),
2. [Database guidance pages (hosted on ScribeHow)](https://bit.ly/CMIP7-DReq-guidance)
3. [v1.2 release webpage](https://wcrp-cmip.org/cmip7-data-request-v1-2/)

Please note that we anticipate two additional releases across the next month: one updating the [Data Request software package (API)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software), and the other (v1.2.1) performing minor technical updates to the variables, mostly confined to the cell methods. This will result in v1.2.1 being released on 25th April 2025. However, these releases do not prevent modelling centres starting to use the Data Request to configure workflows.

If you would like more information about the new structure of the Data Request for CMIP7, or some background information about how the Data Request was developed, you can find this on the [CMIP7 Data Request webpage](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-data-request/).

This release would not have been possible without the immense amount of work contributed by the [Thematic Author Team](https://airtable.com/appVPW6XAZfbOZjYM/shrH4w1SMsaSGOO7F) members and the [Data Request Task Team](https://wcrp-cmip.org/cmip7-task-teams/data-request/).  

### CMIP7 Data Request v1.2 launch session

The Data Request Task Team are holding a virtual launch event following the [Data Request v1.2 release.](https://wcrp-cmip.org/event/data-request-v1-0-launch-1/) The event is aimed at MIPs and Modelling Centres, though anyone from the CMIP Community is invited to register.

During the session, the Task Team and thematic author team representatives will present an overview of the request, including descriptions of the changes in structure since CMIP6, an overview of the information and tools available to you, and an update on the CMIP7 Data Request software package. There will be opportunities for questions and discussion throughout the session.

Please note, this event is being repeated across two sessions to enable participation from colleagues working in different time zones. You only need to attend one of the two meetings.

Register for Session 1: [Monday 19th May, 15:00-16:00 UTC](https://wcrp-cmip.org/event/data-request-v1-2-launch-session-1/)

Register for Session 2: [Tuesday 20th May, 07:00-08:00 UTC](https://wcrp-cmip.org/event/data-request-v1-2-launch-session-2/)

Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## 27th March 2025
### Forcings update

The [CMIP Forcings Task Team](https://wcrp-cmip.org/cmip7-task-teams/forcings/) would like to provide an update on the availability of CMIP7 forcings datasets:

- CMIP7 Anthropogenic short-lived climate forcer (SLCF) and CO2 emissions data is now [available](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/#cmip7). 
- For models with interactive chemistry, all data sets required for piControl and historical simulations are now available.
- For models that require ozone and nitrogen deposition as inputs, we expect ozone and nitrogen deposition piControl datasets to be available before the end of April.
- Please see [https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-forcing-datasets/](https://wcrp-cmip.org/cmip-phases/cmip7/cmip7-forcing-datasets/) for links to the data, where and how to feedback, and how to ensure you stay updated on the latest announcements.


---

## 31st January 2025

### Request for update on your plans for AR7 Fast Track
On the 17 January we provided an update of key CMIP components to facilitate your participation in the AR7 Fast Track simulations (see attached or available for download [here](https://wcrp-cmip.org/wp-content/uploads/2025/01/25-01_Modelling-centre-update_FINAL.pdf)) and also asked you to provide a consolidated response on your centre/group’s planning for AR7 Fast Track simulations in this [short form](https://airtable.com/applbQctZtl09L2Ga/pagZPvPgcuOkVspkx/form) by 08:00 UTC Friday 14th February. A pdf version of the form is also attached but only responses submitted via the [short form](https://airtable.com/applbQctZtl09L2Ga/pagZPvPgcuOkVspkx/form) will be accepted. Although the deadline is 14th February,  ScenarioMIP will meet next week and have requested information on when centres/groups may be initiating scenario simulations to support their own timeline planning. Downstream activities such as CORDEX, ISIMIP and ISMIP7 are also keen to be informed on the latest status to determine their ability to deliver within the AR7 timeframe, which is expected to be confirmed at the IPCC Plenary at the end of February.

### Update on CMIP6Plus stratospheric aerosol optical property and volcanic sulfur emission datasets
Version 1.3.0 of the CMIP6Plus stratospheric aerosol optical property and volcanic sulfur emission datasets are now [available on ESGF](https://esgf-node.ornl.gov/search?project=input4MIPs&activeFacets=%7B%22source_id%22%3A%22UOEXETER-CMIP-1-3-1%22%7D) with succinct documentation [available here](https://docs.google.com/document/d/1blX5kv0We1BteqWzMKs0OuhazAcAonay/edit?usp=sharing&ouid=111400553859688856208&rtpof=true&sd=true). A key development in this version is the addition of small-magnitude volcanic eruption pre-satellite era, addressing an important bias in previous versions. This development means that the piControl climatology for stratospheric aerosol optical properties should be very stable from now on, and that if you start spinning up your model with this version, we expect minor effects when you implement future updates, including the final version that will be frozen for use in the AR7 Fast Track at the end of February. We encourage users to test the available datasets and provide feedback via the input4MIPs_CVs repository discussions on [GitHub](https://github.com/PCMDI/input4MIPs_CVs/discussions).

---

## 30th January 2025
### Data Request v1.1

Dear CMIP Modelling Centres,
 
We are pleased to release [v1.1 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-1/).
 
There are three key components of the request that you can access from today:

1. [The online database (hosted on Airtable)](https://bit.ly/CMIP7-DReq-v1_1),
2. [The software package (hosted on GitHub)](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software).
3. [Database guidance pages (hosted on ScribeHow)](https://bit.ly/CMIP7-DReq-guidance)

 
All information about accessing and using the request is available on our website at [https://wcrp-cmip.org/cmip7-data-request-v1-1](https://wcrp-cmip.org/cmip7-data-request-v1-1) for future reference, including links to guidance documents – please read this carefully.
 
Feedback requested
Modelling centres are invited to provide feedback on v1.1. Feedback mechanisms are the same as in the [previous round of consultation](https://wcrp-cmip.org/cmip7/cmip7-data-request/public-consultation-phase2/). Modelling centres who have provided feedback during previous consultation phases do not need to submit any feedback again, unless you want to update your answers.
 
There are a few high-level questions we would like input on from as many modelling centres as possible. In addition to this, we have three additional feedback options for those who would like to provide greater insight to their centre’s production intent for Opportunities, variables, and variable groups. The links in the list below will direct you to more information about each feedback mechanism.

1. [Overview survey](https://wcrp-cmip.org/cmip7/cmip7-data-request/public-consultation-phase3/#1_the_overview_survey): requested from all modelling centres (estimated ~10-15 minutes to complete).
2. [Technical comments on specific Opportunities, variables, or variable groups: ](https://wcrp-cmip.org/cmip7/cmip7-data-request/public-consultation-phase3/#2_comment_forms)optional for modelling centres.
3. [Production intent for Opportunities and variable groups: optional for modelling centres.](https://wcrp-cmip.org/cmip7/cmip7-data-request/public-consultation-phase3/#3_modelling_centre_production_intent_for_opportunities_and_variable_groups) Information is useful for thematic author teams when undergoing their harmonisation work.
4. [Production intent for Variables](https://wcrp-cmip.org/cmip7/cmip7-data-request/public-consultation-phase3/#4_modelling_centre_production_intent_for_variables): optional for modelling centres. Information is useful for thematic author teams when undergoing their harmonisation work.

 
Detailed feedback is not compulsory though responses to the Overview Survey would be appreciated from as many centres/activities as possible. However, the Data Request Task Team appreciates any feedback to improve the request. 
 
A PDF of the survey and the more detailed feedback form are attached to help consolidate one response from across your modelling centre. However, we will only accept responses via the [online survey form](https://bit.ly/CMIP7-DReq-consultation-survey). The variable spreadsheet is also attached – if you choose to fill in the spreadsheet, please return to the CMIP IPO via email ([cmip-ipo@esa.int](mailto:cmip-ipo@esa.int)). 
 
Feedback Deadlines
The v1.2 release will be published on 31st March 2025. This will be the final major version of the CMIP7 Data Request for the AR7 Fast Track. Feedback must be submitted by 07:00 UTC on 17th March 2025. 
 
The earlier the Task Team receive feedback, the more chance we have to incorporate technical fixes into the database, improving its usability. Key feedback from CMIP6 highlighted that the frequently evolving Data Request caused issues for many modelling centres. The v1.2 release is intended to be the final major release for the AR7 Fast Track, so any updates are requested as soon as possible. A minor release is expected later in 2025 for any small variable fixes.
 
We request one consolidated response from each modelling centre, so please circulate the materials to all necessary people in your centre, collate the responses into the attached feedback spreadsheet and email to [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int). 
 
We would like to thank the thematic author teams for all their hard work developing the request. 
  
Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)
 
Apologies for any cross-posting of this announcement.

---

## 17th January 2025
### AFT updates

Dear All,
 
We are writing to provide an update of key CMIP components to facilitate your participation in the AR7 Fast Track simulations (see attached or available for download [here](https://wcrp-cmip.org/wp-content/uploads/2025/01/25-01_Modelling-centre-update_FINAL.pdf)). The update contains details on:

1. CMIP7 description paper
2. Historical forcing dataset availability
3. Scenarios and harmonisation
4. Data request
5. Rapid Evaluation Framework
 
Given this information, we ask you to provide information on your centre/group’s planning for spin up, piControl, historical and wider AR7 Fast Track simulations in this [short form](https://airtable.com/applbQctZtl09L2Ga/pagZPvPgcuOkVspkx/form) by 08:00 UTC Friday 14th February. This information has been specifically requested from downstream communities such as CORDEX, ISIMIP, ISMIP7 and others to support their planning for contribution to AR7. Please ensure you submit a consolidated response from your centre/group.
 
Best wishes,

CMIP IPO (on behalf of the CMIP Panel and WIP)

---

## 22nd November 2024
### Data Request v1.0

Dear MIPs and Modelling Centres,
 
We are pleased to [release v1.0 of the CMIP7 Data Request](https://wcrp-cmip.org/cmip7-data-request-v1-0). There are two key components of the request that you can access and review from today: 

1. [the online database (hosted on Airtable),](https://bit.ly/CMIP7-DReq-v1_0)
2. [the software package hosted on GitHub](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software). 

 
All information about accessing and using the request is available on our website at [https://wcrp-cmip.org/cmip7-data-request-v1-0](https://wcrp-cmip.org/cmip7-data-request-v1-0) for future reference, including links to guidance documents – please read this carefully.
 
Please feel free to continue to provide feedback using the Excel spreadsheets and/or Variable Comment forms circulated [during the v1.0beta release](https://wcrp-cmip.org/cmip7-data-request-v1-0beta/). These will continuously be incorporated into the request.
 
We would like to thank the thematic author teams for all their hard work developing the request.
 
Best wishes,
CMIP IPO

---

## 13th November 2024
### CMIP6Plus preliminary forcing datasets

A number of CMIP6Plus preliminary forcing datasets have been made [available ](https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/database-views/input4MIPs_delivery-summary_CMIP6Plus.html)via ESGF through the input4MIPs project ([https://aims2.llnl.gov/search/input4MIPs](https://aims2.llnl.gov/search?project=input4MIPs&activeFacets=%7B%22mip_era%22%3A%22CMIP6Plus%22%7D)) and are ready for testing by any interested modelling centres or data analysts.

We encourage users to test the [available datasets](https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/database-views/input4MIPs_delivery-summary_CMIP6Plus.html)and provide feedback via the input4MIPs_CVs repository discussions on [GitHub (https://github.com/PCMDI/input4MIPs_CVs/discussions)](https://github.com/PCMDI/input4MIPs_CVs/discussions). For further details on the CMIP DECK forcing suite please see the [CMIP Forcings Task Team webpage](https://wcrp-cmip.org/cmip7-task-teams/forcings/), the recent open community drop-in session [slides](https://wcrp-cmip.org/wp-content/uploads/2024/10/2024-10-29_Forcings-drop-in_session.pdf) and [recording](https://esait.webex.com/esait/ldr.php?RCID=0fd380e8c773c80bf80453f789c3851c), and the input4MIPs documentation repository ([https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/dataset-overviews/](https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/dataset-overviews/)) 

All CMIP6Plus era data sets are for testing purposes only, i.e. they are not to be relied upon for CMIP7 production runs. CMIP7 datasets to support the AR7 Fast Track will be made available in early 2025.

We would like to extend a huge thank you to the Forcings Task Team for their work in coordinating this effort.

---

## 21st October 2024
### Data Request v1.0beta

Dear CMIP Modelling Centres,
 
We are pleased to release v1.0beta of the CMIP7 Data Request today. There are three key components of the request that you can access and review from today: 

1. [the online database (hosted on Airtable),](https://bit.ly/CMIP7-DReq-v1_0beta)
2. an Excel spreadsheet to gather feedback (attached), and 
3. [the software package hosted on GitHub](https://github.com/CMIP-Data-Request/CMIP7_DReq_Software). 

 
All information for the review is available on our website at [https://wcrp-cmip.org/cmip7-data-request-v1-0beta](https://wcrp-cmip.org/cmip7-data-request-v1-0beta)for future reference including links to guidance documents – please read this carefully.
 
Feedback requested
Modelling centres and MIPs are invited to provide feedback on v1.0beta. Feedback is not compulsory; however, the Data Request Task Team appreciates any feedback to improve the request. The full v1.0 release will be published on 22nd November 2024. The deadline for feedback which you would like to be considered in advance of the full public v1.0 release should be submitted by 23:59 UTC on 17th November 2024. Feedback submitted after this date is still welcome and will be considered for v1.1 later this year. 
 
The earlier the Task Team receive feedback, the more stable future Data Request releases will be. Key feedback from CMIP6 highlighted that a the frequently evolving Data Request caused issues for many modelling centres. The ongoing work and public consultations aim to reduce the number of updates required for the CMIP7 Data Request. Your feedback is essential for this. 
 
We request one consolidated response from each modelling centre, so please circulate the materials to all necessary people in your centre, collate the responses into the attached feedback spreadsheet and email to [cmip-ipo@esa.int](mailto:cmip-ipo@esa.int). 
 
Please visit our dedicated webpage at https://wcrp-cmip.org/cmip7-data-request-v1-0beta/ for detailed information about reading and reviewing the CMIP7 Data Request, including links to guidance documents.
 
Best wishes,
CMIP IPO (on behalf of the Data Request Task Team)

---


