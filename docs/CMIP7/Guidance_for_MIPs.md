---
layout: default
title: CMIP7 Participation Guidance for MIPs
---

# CMIP7 Participation Guidance for MIPs

The [WCRP CMIP7 webpage](https://wcrp-cmip.org/cmip-phases/cmip7/) provides an overview of CMIP7, including community MIPs (Model Intercomparison Projects).

General guidance on setting up a MIP is provided in [Appendix B of Dunne et al. (2025)](https://gmd.copernicus.org/articles/18/6671/2025/#section7).

## What do MIPs need to do and in what order?
The process from first registering as a MIP through to requesting data from experiments is outlined in the following four steps. Details on each step can be found in the relevant sections below.

1. **Register with CMIP IPO:** MIPs must first register with the CMIP IPO to ensure we have relevant contact details for your MIP
2. **Register with the CVs:** Separately, MIPs must also register the name of their activity with the CVs
3. **Experiment registration:** Then, MIPs can register experiments with the CVs. Data for an experiment cannot be published to ESGF without this step being completed
4. **Create Data Request:** MIPs should prepare a Community MIP Data Request and submit to the Unharmonised DR GitHub, to let modelling centres know what variables to produce from which experiments

Questions? See where you can get help in the [Help section](#help) below.

## 1. Registration with the CMIP IPO<a id='step-1'></a>

!!! tip "Key links"

    1. [Check if your MIP is registered with the CMIP IPO in the MIPs Gallery](https://wcrp-cmip.org/mips/#registered_mips)
    2. [Register your MIP with the CMIP IPO](https://wcrp-cmip.org/mips/#mip_registration)
    
The first step for any MIP is registering with the CMIP IPO. [You can register here](https://wcrp-cmip.org/mips/#mip_registration). Once registration has been verified by the IPO, you will see your MIP appear in the [Registered MIPs gallery](https://wcrp-cmip.org/mips/#registered_mips). 

During registration, we ask for MIP scientific and technical contact details - these are important as we will use these for MIP communications, especially during the experiment registration process (see below). If you want any updates to your registered information or contacts, just ask the CMIP IPO.


## 2. Register MIP with the CVs<a id='step-2'></a>

!!! tip "Key links"

    1. [Check if your MIP is registered with the CVs](https://github.com/WCRP-CMIP/cmip7-cmor-tables/blob/main/tables-cvs/split-view/activity_id.json)
    2. [Register your MIP with the CVs](https://github.com/WCRP-CMIP/CMIP7-CVs/issues/new?template=register-activity.yml)

The second step is to register your MIP with the Controlled Vocabularies (CVs) – this is your entry point to the CMIP7 data infrastructure. In the CVs, a MIP is known as an 'activity'.

Information on registering new activities (MIPs) CVs can be found within the CV registration documentation [here](cv_registration.md#23-activity-registration). 

!!! warning "Please note" 

    MIP registration with the IPO and activity registration in the CVs are two distinct steps. All three steps (MIP registration with IPO, activity registration in the CVs, and experiment registration in the CVs) are required before experiments will be accepted into the CVs.

### Step-by-step instructions

1. Complete the [activity registration form](https://github.com/WCRP-CMIP/CMIP7-CVs/issues/new?template=register-activity.yml)
2. Automated GitHub actions will generate a pull request using the information you have provided
3. If the CVs team have any questions, they will tag you directly in the GitHub pull request
4. The CMIP IPO will confirm that the MIP has also been registered with them
5. Once all questions are answered, and the CMIP IPO has confirmed step 4, the pull request will be merged and your activity is registered!

## 3. Experiment registration<a id='step-3'></a>

!!! tip "Key links"

    1. [Check if your experiments are registered with the CVs](https://github.com/WCRP-CMIP/cmip7-cmor-tables/blob/main/tables-cvs/split-view/experiment_id.json)
    2. [Register your experiments](https://github.com/WCRP-CMIP/CMIP7-CVs/issues/new?template=register-experiment.yml)
    3. [Guidance on naming MIP experiments](https://doi.org/10.5281/zenodo.14929768)

To register your experiments in the CVs you must also complete a registration form. Data cannot be published to ESGF without experiment registration being complete. Please also note that experiments will not be accepted and merged into the CVs until both regsitration with the IPO and CVs is completed.

If experiment registrations come in from anyone other than the MIP scientific/technical contacts (as registered in [Step 1](#step-1) Registration with the CMIP IPO), the CMIP IPO will require confirmation from the MIP scientific/technical leads that they approve the experiments.

### Step-by-step instructions

1. Complete the [experiment registration form](https://github.com/WCRP-CMIP/CMIP7-CVs/issues/new?template=register-experiment.yml).
2. Automated GitHub actions will generate a pull request using the information you have provided.
3. If the CVs team have any questions, they will tag you directly in the GitHub pull request. 
4. The CMIP IPO will confirm with the MIP science leads that the experiments are approved.
5. Once all questions are answered, and the CMIP IPO has confirmed step 4, the pull request will be merged and your experiments are registered!

If you need to register more than 10 experiments at one time, and you are comfortable with GitHub, then using the forms is likely not the most efficient registration method for you. In this case, [create an Issue in the CVs GitHub](https://github.com/WCRP-CMIP/CMIP7-CVs/issues) and tag @znichollscr, who can provide some guidance on bulk registrations.

!!! warning "Please note" 
    With experiment registrations often arriving in bursts, the CVs team work hard to respond to all requests as quickly as they can. Given their high workload, they will not always be able to follow up with reminders if you do not respond to questions. We appreciate you responding to questions quickly to ease this.

### Experiment names

There is [guidance on creating CMIP experiment names](https://doi.org/10.5281/zenodo.14929768) available. One key constraint is name length – names should be kept to 20 characters or fewer. If you really want/need a longer experiment name:

1. Submit the form as usual (with the longer name)
2. Ignore validation errors which will appear on submission
3. After submitting, leave a comment on why you need the longer name.	

Please note, this will add extra manual work, so experiment approval will be slowed down significantly.

### From the CVs to the CMOR tables

1. The CVs team may create summary pull requests to merge all your experiments or activity registrations at the same time. Keep an eye on GitHub notifications to check if you have been pinged to answer a question.
2. Once experiments/activities are merged into the CVs, it can take 3-4 days for them to be propagated across the CMIP infrastructure and appear in ESGVoc and the CMOR tables.

## 4. Create a data request<a id='step-4'></a>

!!! tip "Key links"

    1. [Unharmonised DR repository](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised)
    2. [Detailed technical workflow](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised/blob/main/README_workflow.md)

The Harmonised CMIP7 Data Request was created through a highly managed process of consultation and co-creation, and includes requests for data from the Assessment Fast Track and several Community MIPs. This process, which enabled multiple overlapping requirements from a wide range of communities to be coordinated, is now complete. Updates to the Harmonised Data Request will only be made in exceptional circumstances where critical errors are found. You can find the latest version of the [Harmonised request here](https://wcrp-cmip.org/cmip7-data-request-latest).

The Unharmonised Data Request will complement the Harmonised DR by allowing Community MIPs to continue to generate and share bespoke individual Data Requests as needed. In the Unharmonised DR, MIP leads are responsible for scientific approval, with CMIP responsible for technical validation, in collaboration with MIP proposers. Data Requests will not be accepted and merged until both registration with the IPO and CVs is completed and experiments are accepted in the CVs.

### Data request terminology and structure
We are using the same structure for data requests as used in the Harmonised DR:

1. **Opportunities:** Each DR Opportunity lists variables needed from a set of experiments and explains why they're requested
2. **Variable groups:** Each denotes a useful grouping of variables (e.g. daily atmospheric variables) with an assigned priority level (High, Medium, or Low)
3. **Experiment groups:** Each denotes a convenient grouping CMIP7 experiments (e.g. ‘DECK’, ‘PMIP’)

For the Unharmonised DR, we ask you to create yaml files (from provided templates) specifying the Opportunities, Experiment Groups, and Variable Groups associated with your DR. You may reuse any of the Experiment Groups and/or Variable Groups from either the Harmonised or other Unharmonised requests.

### Step-by-step instructions

1. Get a local copy of the [Unharmonised DR repo](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised) (see the [technical workflow](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised/blob/main/README_workflow.md#1-clone-the-repository) for how)
2. Make an Opportunity file by copying a template file then editing it
3. Repeat step 2 for Variable Groups and Experiment Groups. Please note, Opportunity files, Variable Group files, and Experiment Group files can be created in any order (they will be submitted in a pull request together).
4. Check the technical validity of the created files (a python tool is provided for this)
5. Once happy, submit the pull request to the Unharmonised repo.
6. If data request comes in from anyone other than the MIP scientific/technical contacts, the CMIP IPO will require confirmation from the MIP scientific leads that they approve the DR.
7. Once the request has been reviewed and the CMIP IPO has confirmed Step 6, the pull request will be merged!

There is a detailed [technical workflow available in the Unharmonised DR repository](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised/blob/main/README_workflow.md) with the exact commands to use for the above steps.

### Notes on the Unharmonised Data Request

1. **No new variables at this time:** Currently,  you may request any variable which is in the Harmonised DR. The process for creating and requesting new variables is still under development. We plan to share more details on this in 2027.
2. **Airtable viewer not currently implemented:** You can continue to [view the Harmonised DR in Airtable](https://bit.ly/CMIP7-DReq-latest) as before, but currently we do not plan to create an equivalent viewer for the Unharmonised DR. Discussions on this continue and we will keep you updated if plans change.

3. **The Harmonised DR cannot be updated via this process:** The workflow described here is for adding or modifying content in the Unharmonised DR. As noted above, the CMIP7 Harmonised DR is considered stable an will only be changed in exceptional circumstances. Its content cannot be changed via the Unharmonised workflow. Issues pertaining to Harmonised DR content can be [raised here](https://github.com/CMIP-Data-Request/CMIP7_DReq_Content/issues).

## How to get help<a id='help'></a>

### Questions about CVs registrations?

1. Best option: Create an issue in the [CMIP7 CVs GitHub repository](https://github.com/WCRP-CMIP/CMIP7-CVs/issues)
2. For open issues/pull requests: Tag @znichollscr, @ltroussellier, or @cmip-ipo
3. Other: You can always email cmip-ipo@esa.int

### Questions about Data Requests?

1. Best option: Create an issue in the [Unharmonised Data Requests GitHub repository](https://github.com/CMIP-Data-Request/CMIP7_DReq_Unharmonised)
2. For open issues/pull requests: Tag @jamesanstey, @bethdingley, or @cmip-ipo
3. Other: You can always email cmip-ipo@esa.int

### Questions about anything else?
You can always email cmip-ipo@esa.int.
