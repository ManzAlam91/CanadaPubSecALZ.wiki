cATO Continuous Authority to Operate - renaming to CCM Continuous Compliance Monitoring

Follow
1

Edit

Singh J
Jan 9
Continuous Authority to Operate
Include table of contents:

Contents
[Continuous Authority to Operate](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#continuous-authority-to-operate)
[Introduction](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#introduction)
[Audience](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#audience%5B%5D(https%3A%2F%2Fdev.azure.com%2Fjdcp%2Fcloud%2520operations%2F_wiki%2Fwikis%2Fcloud-ops-wiki%2F316%2Fsop-template%3Fanchor%3Daudience))
[Prerequisites/Requirements](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#prerequisites%2Frequirements)
[Procedure - insert how to deploy solution and or promote form Dev to STG or PROD](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#procedure---insert-how-to-deploy-solution-and-or-promote-form-dev-to-stg-or-prod)
[Step 1: Step Name(https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-1%3A-%5Bstep-name%5D)](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#step-1%3A-%5Bstep-name%5D%5B%5D(https%3A%2F%2Fdev.azure.com%2Fjdcp%2Fcloud%2520operations%2F_wiki%2Fwikis%2Fcloud-ops-wiki%2F316%2Fsop-template%3Fanchor%3Dstep-1%253a-%255bstep-name%255d))
[Step 2: Step Name(https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-2%3A-%5Bstep-name%5D)](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#step-2%3A-%5Bstep-name%5D%5B%5D(https%3A%2F%2Fdev.azure.com%2Fjdcp%2Fcloud%2520operations%2F_wiki%2Fwikis%2Fcloud-ops-wiki%2F316%2Fsop-template%3Fanchor%3Dstep-2%253a-%255bstep-name%255d))
[Step 3: Step Name(https://dev.azure.com/JDCP/Cloud%20Operations/_wiki/wikis/Cloud-Ops-Wiki/316/SOP-Template?anchor=step-3%3A-%5Bstep-name%5D)](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#step-3%3A-%5Bstep-name%5D%5B%5D(https%3A%2F%2Fdev.azure.com%2Fjdcp%2Fcloud%2520operations%2F_wiki%2Fwikis%2Fcloud-ops-wiki%2F316%2Fsop-template%3Fanchor%3Dstep-3%253a-%255bstep-name%255d))
[Additional features](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#additional-features)
[Microsoft questions](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#microsoft-questions)
[Rough Notes / to does](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#rough-notes-%2F-to-does)
[Next steps](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#next-steps)
[Conclusion](https://dev.azure.com/DIMSecur-DSecurGI/cATO-DimSec/_wiki/wikis/cATO-DimSec.wiki/3/cATO-Continuous-Authority-to-Operate-renaming-to-CCM-Continuous-Compliance-Monitoring#conclusion)
Introduction
Provide a brief introduction to the procedure, including its purpose and scope.
cATO (will be renamed to Continuous Compliance Monitoring CCM) Is a set of tools to aid in initial evidence gathering for SAA plus continuously monitor compliance of the related controls in the related tailored controls sets . Primarily at PBMM with future additions to include CG and PBHVA control overlays

Audience
This project continues the efforts of [ICTRA and RCAF](https://dev.azure.com/DGICFD-DGDFCI/ICTRA-DND-DevSecOps/_wiki/wikis/ICTRA-DND-DevSecOps.wiki/280/DevSecOps) to SAA and upgrade further the cATO platform first for Azure then AWS and GCP. The picture below is our OV-1. We will need to add users and Note that it will only accessible via DWAN and or PAW.

FutureState.jpg

Prerequisites/Requirements
List any prerequisites or requirements necessary before starting the procedure.

Access to the related code base and Azure DevOps access
Necessary permissions - to be detailed on permissions to run ci cd pipeline to create related azure functions and Power BI report templates
Required tools and software
Procedure - insert how to deploy solution and or promote form Dev to STG or PROD
Outline the steps involved in the procedure in a clear and concise manner.

Step 1: [Step Name]
Describe the first step in the procedure. Use bullet points, code blocks, or any other formatting as needed.
Sample code or configuration if applicable.

Step 2: [Step Name]
Describe the second step. Reference user stories or features as needed.
[#4828](https://dev.azure.com/JDCP/97b30b0b-d580-487f-a795-9c251888c4b6/_workitems/edit/4828)

Step 3: [Step Name]
Describe the third step. Include mermaid diagrams as needed.

Start

Define Requirements

Plan Work

Code

Test

Build

Deploy

Additional features
AU controls verify via API that resources in a sub are configured to write logs to correct LAW linked to sentinel

Add a Search bar instead of listing all the subs on left hand panel

31 controls not visible on NDDN-DLCSPM-ADMMAT-EIS-devtstSub – is this a bug or because of leveraging PaaS services (" More than 31 Controls which basically are policies are being projected")

Links to ADO and confirmation of DAST and SAST tools

CI CD integration /promotion approval processes ?

Add the AI capability usecase to read a conops document as a POC to check the functioning of the non technical controls.

Microsoft questions
Bug listed above

Moving Report file to a common location – I can do this is if no one else can

Propose a subdirectory in the security folder (shared w DIMsecure and JDCP)

Rough Notes / to does
Next steps
Have Tom/Ezhil a walkthrough of the Bicep code (Greg while acting)

Link to previous version

Review outstanding controls list and plan for solutions

Generate AVD DAW desktops then migrate to PAW ASAP

Outline how Change Management will be addressed

ConOps notes – generate in wiki?

Incorporate how to run report

How to grant access  (should be tied to a group)

Backup plan

Review Note from Nic P

Deploy as well to sandbox ? Yes no ?

Conclusion
Summarize the procedure and its outcomes. Encourage the reader to provide feedback or seek assistance if needed.