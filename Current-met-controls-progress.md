Initiatives and Their Corresponding Policies





The **Azure Initiatives** closely align with a subset of the 31 **security controls**. Each **Azure Initiative** has at least one associated **Azure Policy** which directly correlates to the security requirement(s) of each security control. The mappings of security requirements and policies require both review and agreement from the **S A & A** team (under DimSSecur). Please note based on this review, the associated Azure policies are subject to change. Listed below is our best effort at mapping those security requirements.
**This page is being worked on. Currently. researching how to bring in the large amount of text (without losing the format) for the control's objective.
  
| Security Name | Security Control | Requirement              | Initiative Name | Policy |
| --- | --- | --- | --- | --- |
| Information Flow Enforcement | AC-4 | Control Objective | JDCP-AC4 |  |
| Boundary Protection | SC-7 | (A) The information system monitors and controls communications at the external boundary of the system and at key internal boundaries within the system. |  |  |
|  | SC-7 | Monitor missing Endpoint Protection in Azure Security Center | JDCP-SC7 |  |
|  | SC-7 | (B) The information system implements sub-networks for publicly accessible system components that are [Selection: physically; logically] separated from internal organizational networks. | JDCP-SC7 | Endpoint protection solution should be installed on virtual machine scale sets |
|  | SC-7 | (C) The information system connects to external networks or information systems only through managed interfaces consisting of boundary protection devices arranged in accordance with an organizational security architecture | JDCP-SC7 | [Preview]: Storage account public access should be disallowed |
| Cryptographic Protection | SC-13 | (A) The information system implements cryptographic protections using cryptographic systems that comply with applicable GC legislation and TBS policies, directives and standards. | JDCP-SC13 | Virtual machines should encrypt temp disks, caches, and data flows between Compute |
| Baseline Configurations | CM-2 | (A) The organization develops, documents, and maintains under configuration control, a current baseline configuration of the information system. | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected SQL Managed Instances |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected Azure SQL servers |
|  | CM-2 |  | JDCP-CM2 | Microsoft Defender for Storage should be enabled |
|  | CM-2 |  | JDCP-CM2 | Microsoft Defender for Containers should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected SQL Managed Instances |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected SQL Managed Instances |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected Azure SQL servers |
|  | CM-2 |  | JDCP-CM2 | Microsoft Defender for Storage should be enabled |
|  | CM-2 |  | JDCP-CM2 | Microsoft Defender for Containers should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for App Service should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for Azure SQL Database servers should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL servers on machines should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for Key Vault should be enabled |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected SQL Managed Instances |
|  | CM-2 |  | JDCP-CM2 | Azure Defender for SQL should be enabled for unprotected Azure SQL servers |
| Flaw Remediation | SI-2 | (A) The organization identifies, reports, and corrects information system flaws. | JDCP-SI2 |  |
|  | SI-2 | (B) The organization tests software and firmware updates related to flaw remediation for effectiveness and potential side effects before installation. | JDCP-SI2 |  |
|  | SI-2 | (C) The organization installs security-relevant software and firmware updates within the organizational configuration management process. | JDCP-SI2 |  |
|  | SI-2 | (D) The organization incorporates flaw remediation into the organizational configuration management process. | JDCP-SI2 |  |
| Software, Firmware, and Information Integrity | SI-7 | (A) The organization employs integrity verification tools to detect unauthorized changes to [Assignment: organization-defined software, firmware, and information]. | JDCP-SI7 | Virtual machines should encrypt temp disks, caches, and data flows between Compute |
| Account Management | AC-2 | (A) The organization identifies and selects the following types of information system accounts to support organizational missions/business functions (i.e., individual, group, system, application, guest/anonymous, and temporary) | JDCP-AC2 | Azure Role-Based Access Control (RBAC) should be used on Kubernetes Services |
|  | AC-2 | (B) The organization assigns account managers for information system accounts. |  |  |
|  |  |  |  |  |
|  | AC-2 | (C) The organization establishes conditions for group and role membership. |  |  |
|  |  |  |  |  |
|  | AC-2 | (D) The organization specifies authorized users of the information system, group and role membership, and access authorizations (i.e., privileges) and other attributes (as required) for each account. |  |  |
|  |  |  |  |  |
|  | AC-2 | (E) The organization requires approvals by [Assignment: organization-defined personnel or roles] for requests to create information system accounts. |  |  |
|  |  |  |  |  |
|  | AC-2 | (F) The organization creates, enables, modifies, disables, and removes information system accounts in accordance with [Assignment: organization-defined procedures or conditions]. |  |  |
|  |  |  |  |  |
|  | AC-2 | G) The organization monitors the use of information system accounts. |  |  |
|  |  |  |  |  |
|  | AC-2 | (H) The organization notifies account managers: |  |  |
|  |  |  |  |  |
|  | AC-2 | (H) (a) When accounts are no longer required; |  |  |
|  |  |  |  |  |
|  | AC-2 | (H) (b) When users are terminated or transferred; and |  |  |
|  |  |  |  |  |
|  | AC-2 | (H) (c) When individual information system usage or need-to-know changes. |  |  |
|  |  |  |  |  |
|  | AC-2 | (I) The organization authorizes access to the information system based on: |  |  |
|  |  |  |  |  |
|  | AC-2 | (I) (a) ) A valid access authorization; |  |  |
|  |  |  |  |  |
|  | AC-2 | (I) (b) ) Intended system usage; and |  |  |
|  |  |  |  |  |
|  | AC-2 | (I) (c) ) Other attributes as required by the organization or associated missions/business functions. |  |  |
|  |  |  |  |  |
|  | AC-2 | (J) The organization reviews accounts for compliance with account management requirements at least annually. |  |  |
|  |  |  |  |  |
|  | AC-2 | (K) The organization establishes a process for reissuing shared/group account credentials (if deployed) when individuals are removed from the group |  |  |
|  |  |  |  |  |
| Software, Firmware, and Information Integrity | SI-7 | (A) The organization employs integrity verification tools to detect unauthorized changes to [Assignment: organization-defined software, firmware, and information].. | JDCP-SI7 |  |
| Access Enforcement | AC-3 | (A) The information system enforces approved authorizations for logical access to information and system resources in accordance with applicable access control policies. | JDCP-AC3 | Azure Role-Based Access Control (RBAC) should be used on Kubernetes Services |
|  | AC-3 |  | JDCP-AC3 | Accounts with owner permissions on Azure resources should be MFA enabled |
|  | AC-3 |  | JDCP-AC3 | Accounts with write permissions on Azure resources should be MFA enabled |
|  | AC-3 |  | JDCP-AC3 | Accounts with read permissions on Azure resources should be MFA enabled |
|  | AC-3 |  | JDCP-AC3 | Accounts with owner permissions on Azure resources should be MFA enabled |
| Authentication Management | IA-5 | (A) The organization manages information system authenticators by verifying, as part of the initial authenticator distribution, the identity of the individual, group, role, or device receiving the authenticator. | JDCP-IA5 | Accounts with owner permissions on Azure resources should be MFA enabled |
|  | IA-5 |  | JDCP-IA5 | Accounts with write permissions on Azure resources should be MFA enabled |
| Role-based Training | AT-3 | Control's Objective | JDCP-AT3 |  |
| Boundary Protection | SC-7 | (A) The information system monitors and controls communications at the external boundary of the system and at key internal boundaries within the system. | JDCP-SC7 |  |
|  | SC-7 | (B) The information system implements sub-networks for publicly accessible system components that are [Selection: physically; logically] separated from internal organizational networks. | JDCP-SC7 |  |
|  | SC-7 | (C) The information system connects to external networks or information systems only through managed interfaces consisting of boundary protection devices arranged in accordance with an organizational security architecture | JDCP-SC7 |  |
| Protection of information at rest | SC-28 | Control's Objective | JDCP-SC28 | Transparent Data Encryption on SQL databases should be enabled |
|  | SC-28 |  | JDCP-SC28 | Defender for Storage |
|  | SC-28 |  | JDCP-SC28 | Storage accounts should use customer-managed key for encryption |
|  | SC-28 |  | JDCP-SC28 | SQL servers should use customer-managed keys to encrypt data at rest |
|  | SC-28 |  | JDCP-SC28 | SQL managed instances should use customer-managed keys to encrypt data at rest |
| Session Termination | AC-12 | (A) The information system automatically terminates a user session after [Assignment: organization-defined conditions or trigger events requiring session disconnect]. | JDCP-AC12 | 7 1/2 hour session timeout |
| Intra Identity |  |  |  |  |
| Auditable Events | AU-2 | (A) The organization determines that the information system is capable of auditing the following events: [privileged user/process events (at a minimum): | JDCP-AU2 | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
|  | AU-2 | 1) Successful and unsuccessful attempts to access, modify, or delete security objects (Security objects include audit data, system configuration files and file or users’ formal access permissions.); | JDCP-AU2 | Log Analytics extension should be enabled in virtual machine scale sets for listed virtual machine images |
|  | AU-2 | 2) Successful and unsuccessful logon attempts; | JDCP-AU2 | An activity log alert should exist for specific Administrative operations |
|  | AU-2 | 3) Privileged activities or other system level access (see notes for AU-2 (4)); | JDCP-AU2 | An activity log alert should exist for specific Policy operations |
|  | AU-2 | 4) Starting and ending time for user access to the system; | JDCP-AU2 | An activity log alert should exist for specific Security operations |
|  | AU-2 | 5) Concurrent logons from different workstations; and | JDCP-AU2 | App Service apps should have resource logs enabled |
|  | AU-2 | 6) All program initiations (see notes for AU-2 (4)) unprivileged user/process events (at a minimum): | JDCP-AU2 | Resource logs in Logic Apps should be enabled |
|  | AU-2 | i. Successful and unsuccessful attempts to access, modify, or delete security objects; |  |  |
|  | AU-2 | ii. Successful and unsuccessful logon attempt; | JDCP-AU2 | Resource logs in Azure Stream Analytics should be enabled |
|  | AU-2 | iii. Starting and ending time for user access to the system; and | JDCP-AU2 | Resource logs in IOT Hub should be enabled |
|  | AU-2 | iv. Concurrent logons from different workstations. [Assignment: organization-defined auditable events]. | JDCP-AU2 | Resource logs in Event Hub should be enabled |
|  | AU-2 | (B) The organization coordinates the security audit function with other organizational entities requiring audit-related information to enhance mutual support and to help guide the selection of auditable events. | JDCP-AU2 | Resource logs in Search services should be enabled |
|  | AU-2 | (C) The organization provides a rationale for why the auditable events are deemed to be adequate to support after-the-fact investigations of security incidents | JDCP-AU2 | Resource logs in Service Bus should be enabled |
|  | AU-2 | (D) The organization determines that the following events are to be audited within the information system: [Assignment: organization-defined audited events (the subset of the auditable events defined in AU-2 a.) along with the frequency of (or situation requiring) auditing for each identified event]. The organization determines, based on current threat information and ongoing assessment of risk, that the following events are to be audited within the information system: immediately upon suspicion of a security event/incident or at least monthly (PBMM) or at least weekly (SMM and above). | JDCP-AU2 | Resource logs in Data Lake Analytics should be enabled |
|  | AU-2 |  | JDCP-AU2 | Resource logs in Batch Accounts should be enabled |
| Content of Audit Records | AU-3 | JDCP-AU3 | (A) The information system generates audit records containing information that establishes what type of event occurred, when the event occurred, where the event occurred, the source of the event, the outcome of the event, and the identity of any individuals or subjects associated with the event. | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
| Audit Review, Analysis, and Reporting | AU-6 | JDCP-AU6 | (A) The organization reviews and analyzes information system audit records on a weekly basis for indications of inappropriate or unusual activity. | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
|  | AU-6 | JDCP-AU6 | (B) The organization reports security incident information to designated authorities. |  |
| Incident Reporting | IR-6 | JDCP-IR6 | (A) The organization requires personnel to report suspected security incidents to the organizational incident response capability within [Assignment: organization-defined time period]. | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
|  | IR-6 | JDCP-IR6 | (B) The organization reports security incident information to designated authorities. | Log Analytics extension should be enabled in virtual machine scale sets for listed virtual machine images |
| Malicious Code Protection | SI-3 | JDCP-SI3 | (A) The organization employs malicious code protection mechanisms at information system entry and exit points to detect and eradicate malicious code. | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
|  | SI-3 | JDCP-SI3 | (B) The organization updates malicious code protection mechanisms whenever new releases are available in accordance with organizational configuration management policy and procedures. | Log Analytics extension should be enabled in virtual machine scale sets for listed virtual machine images |
|  | SI-3 | JDCP-SI3 | (C) The organization configures malicious code protection mechanisms to: | Log Analytics extension should be enabled in virtual machine scale sets for listed virtual machine images |
|  | SI-3 | JDCP-SI3 | (a) Perform periodic scans of the information system [at least weekly and real-time scans of files from external sources at as the files are downloaded, opened, or executed in accordance with organizational security policy; and |  |
|  | SI-3 | JDCP-SI3 | (b) block and/or quarantine malicious code; and send alert to the system administrator; in response to malicious code detection. |  |
|  | SI-3 | JDCP-SI3 | (D) The organization addresses the receipt of false positives during malicious code detection and eradication and the resulting potential impact on the availability of the information system. |  |
| Information System Monitoring | SI-4 | JDCP-SI4 | (A) The organization monitors the information system to detect: | [Preview]: Log Analytics Extension should be enabled for listed virtual machine images |
|  | SI-4 | JDCP-SI4 | (a) Attacks and indicators of potential attacks in accordance with [Assignment: organization-defined monitoring objectives] The organization monitors events on the information system in accordance with normal industry practices, DND security and monitoring policies and detects information system attacks.; and | Log Analytics extension should be enabled in virtual machine scale sets for listed virtual machine images |
|  | SI-4 | JDCP-SI4 | (b) Unauthorized local, network, and remote connections. |  |
|  | SI-4 | JDCP-SI4 | (B) The organization identifies unauthorized use of the information system through [Assignment: organization-defined techniques and methods] |  |
|  | SI-4 | JDCP-SI4 | (C) The organization deploys monitoring devices: (i) strategically within the information system to collect organization-determined essential information; and (ii) at ad hoc locations within the system to track specific types of transactions of interest to the organization. |  |
|  | SI-4 | JDCP-SI4 | (D) The organization protects information obtained from intrusion-monitoring tools from unauthorized access, modification, and deletion. |  |
|  | SI-4 | JDCP-SI4 | (E) The organization heightens the level of information system monitoring activity whenever there is an indication of increased risk to organizational operations and assets, individuals, other organizations, or Canada based on law enforcement information, intelligence information, or other credible sources of information. |  |
|  | SI-4 | JDCP-SI4 | (F) The organization obtains legal opinion with regard to information system monitoring activities in accordance with GC legislation and TBS policies, directives and standards. |  |
|  | SI-4 | JDCP-SI4 | (G) The organization provides [Assignment: organization-defined information system monitoring information] to [Assignment: organization-defined personnel or roles] [Selection (one or more): as needed; [Assignment: organization-defined frequency]]. |  |
| Honeypots | SC-26 | JDCP-SC26 | Control's Objective |  |
| Security Engineering Principles | SA-8 | JDCP-SA8 | Control's Objective |  |
| Access Agreements | PS-6 | Control's Objective | JDCP-PS6 |  |
| Information Leakage | PE-19 | Control's Objective | JDCP-PE19 |  |
| Information System Connections | CA-3 | Control's Objective | JDCP-CA3 |  |
| Vulnerability Scanning | RA-5 | (A) The organization scans for vulnerabilities in the information system and hosted applications at least monthly for operating systems/infrastructure, at least quarterly for web applications and databases and when new vulnerabilities potentially affecting the system/applications are identified and reported. | JDCP-RA5 |  |
|  | RA-5 | (B) The organization employs vulnerability scanning tools and techniques that promote interoperability among tools and automate parts of the vulnerability management process by using standards for: |  | JDCP-RA5 |
|  | RA-5 | (a) Enumerating platforms, software flaws, and improper configurations. |  | JDCP-RA5 |
|  | RA-5 | (b) Formatting and making transparent, checklists and test procedures; and |  | JDCP-RA5 |
|  | RA-5 | (c) Measuring vulnerability impact. |  | JDCP-RA5 |
|  | ( RA-5 | C) The organization analyzes vulnerability scan reports and results from security control assessments. |  | JDCP-RA5 |
|  | RA-5 | (D) The organization remediates legitimate vulnerabilities within 7 days for high risk vulnerabilities, and within 30 days for low-moderate vulnerabilities in accordance with an organizational assessment of risk. |  | JDCP-RA5 |
|  | RA-5 | (E) The organization shares information obtained from the vulnerability scanning process and security control assessments with designated personnel throughout the organization to help eliminate similar vulnerabilities in other information systems (i.e., systemic weaknesses or deficiencies) |  | JDCP-RA5 |
| Physical Access Control | PE-3 | Control's Objective | JDCP-PE3 |  |
| Least Privilege | AC-6 | Control's Objective | JDCP-AC6 |  |
| Session Termination | AC-12 | Control's Objective | JDCP-AC12 |  |
| Identification and Authentication (Organizational Users) | IA-2 | Control's Objective | JDCP-IA2 |  |
| Acquisition Process | SA-4 | Control's Objective | JDCP-SA4 |  |
| Media Access | MP-2 | Control's Objective | JDCP-MP2 |  |
| Monitoring for information disclosure | AU-13 | Control's Objective | JDCP-AU13 |