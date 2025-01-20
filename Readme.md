Continuous Authority to Operate 
===========================================================================================================================================================================================

Include table of contents:

[[_TOC_]]


## Introduction
-----------------------------------------------------------------------------------------------------------------------------

Provide a brief introduction to the procedure, including its purpose and scope. 
cATO (will be renamed to Continuous Compliance Monitoring CCM) Is a set of tools to aid in initial evidence gathering for SAA plus continuously monitor compliance of the related controls in the related tailored controls sets . Primarily at PBMM with future additions to include CG and PBHVA control overlays 

Audience[](https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=audience)
---------------------------------------------------------------------------------------------------------------------
This project continues the efforts of [ICTRA and RCAF](https://dev.azure.com/DGICFD-DGDFCI/ICTRA-DND-DevSecOps/_wiki/wikis/ICTRA-DND-DevSecOps.wiki/280/DevSecOps) to SAA and upgrade further the cATO platform first for Azure then AWS and GCP. The picture below is our OV-1. We will need to add users and Note that it will only accessible via DWAN and or PAW.

![FutureState.jpg](https://dev.azure.com/DGICFD-DGDFCI/3438ae6d-ac6c-420e-ae2d-c01169f68919/_apis/git/repositories/4c50b3d6-d28c-4836-b15d-bac8d0bb1e63/Items?path=/.attachments/FutureState-edc3b8cc-e336-405b-ab41-f9d9ece74009.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster) 


## Prerequisites/Requirements
---------------------------------------------------------------------------------------------------------------------------------------------------------

List any prerequisites or requirements necessary before starting the procedure.
*   Access to the related code base and Azure DevOps access
*   Necessary permissions - to be detailed on permissions to run ci cd pipeline to create related azure functions and Power BI report templates
*   Required tools and software

## Procedure - insert how to deploy solution and or promote form Dev to STG or PROD
-----------------------------------------------------------------------------------------------------------------------

Outline the steps involved in the procedure in a clear and concise manner.

### Step 1: [Step Name][](https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-1%3A-%5Bstep-name%5D)

Describe the first step in the procedure. Use bullet points, code blocks, or any other formatting as needed.
`Sample code or configuration if applicable.`

### Step 2: [Step Name][](https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-2%3A-%5Bstep-name%5D)

Describe the second step. Reference user stories or features as needed.
[#4828](https://dev.azure.com/JDCP/97b30b0b-d580-487f-a795-9c251888c4b6/_workitems/edit/4828)

### Step 3: [Step Name][](https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-3%3A-%5Bstep-name%5D)

Describe the third step. Include mermaid diagrams as needed.

Start

Define Requirements

Plan Work

Code

Test

Build

Deploy

## Additional features
-----------------------------------------------------------------------------------------------------------------------------------

- AU controls verify via API that resources in a sub are configured to write logs to correct LAW linked to sentinel 

- Add a Search bar instead of listing all the subs on left hand panel

- 31 controls not visible on NDDN-DLCSPM-ADMMAT-EIS-devtstSub – is this a bug or because of leveraging PaaS services (" More than 31 Controls which basically are policies are being projected")

- Links to ADO and confirmation of DAST and SAST tools  

- CI CD integration /promotion approval processes ? 

- Add the AI capability usecase to read a conops document as a POC to check the functioning of the non technical controls. 

## Microsoft questions
-----------------------------------------------------------------------------------------------------------------------------------

Bug listed above  

1. Moving Report file to a common location – I can do this is if no one else can  

1. Propose a subdirectory in the security folder (shared w DIMsecure and JDCP)

## Rough Notes / to does
-------------------------------------------------------------------------------------------------------------------------

### Next steps  

1. Have Tom/Ezhil a walkthrough of the Bicep  code (Greg while acting)

1. Link to previous version  

1. Review outstanding controls list and plan for solutions 

1. Generate AVD DAW desktops then migrate to PAW ASAP 

1. Outline how Change Management will be addressed

1. ConOps notes – generate in wiki? 

1. Incorporate how to run report 

1. How to grant access  (should be tied to a group) 

1. Backup plan  

1. Review Note from Nic P 

1. Deploy as well to sandbox ? Yes no ? 






## Conclusion
-------------------------------------------------------------------------------------------------------------------------

Summarize the procedure and its outcomes. Encourage the reader to provide feedback or seek assistance if needed.

![localarch](https://github.com/user-attachments/assets/17691a19-620f-4000-8606-fd59ad690094)

