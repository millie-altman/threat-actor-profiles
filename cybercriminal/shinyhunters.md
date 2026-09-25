# Threat Actor Profile: ShinyHunters

## FBIJobs.gov Incident | Data Theft Claims | September 2026

**Analyst:** Millie Altman  
**Classification:** UNCLASSIFIED // FOR PORTFOLIO USE  
**Profile Version:** 1.0  
**Last Updated:** September 25, 2026  
**Assessment Status:** Developing — the FBI has not confirmed the extent of access or data loss

---

## Quick Reference

| Attribute | Detail |
| --- | --- |
| Common Name | ShinyHunters |
| Actor Type | Cybercriminal name associated with data theft and extortion |
| Motivation | Historically financial; the stated demand in this incident concerns an FBI advisory |
| Target in This Incident | FBIJobs.gov and potentially systems or providers supporting the portal |
| Claimed Data | FBI employee and job applicant information |
| Claimed Entry Point | Oracle PeopleSoft vulnerability; unverified for this incident |
| Confirmed Public Response | FBI investigation, including work with third-party providers |
| Key Uncertainty | Whether access originated in an FBI system or a third-party environment, and what data was accessed |

---

## Strategic Assessment

On September 22, 2026, actors using the ShinyHunters name claimed to have compromised the FBI and obtained sensitive information about employees and job applicants. The FBI acknowledged the claim on September 23 and said it was investigating activity involving **FBIJobs.gov**. Its statement left the point of breach undetermined: investigators had not established whether it was a third-party provider or the FBI’s own enterprise environment.

The distinction matters. A claim to possess FBI-related records does not, by itself, establish access to the FBI’s broader network. Likewise, reports that samples contain information corresponding to real personnel do not establish where those records originated or validate the group’s claimed volume of stolen data. As of this profile’s update, the incident’s scope and technical cause remain unresolved.

**Analyst assessment:** The most consequential near-term risk is potential exposure of personnel and applicant information. Such information could support targeted phishing, impersonation, harassment, or further attempts to gain access. Those are plausible downstream risks, **not confirmed outcomes of this incident**.

---

## What Happened

| Date | Publicly reported development |
| --- | --- |
| September 22, 2026 | ShinyHunters publicly claimed a compromise involving the FBI and employee or applicant data. |
| September 23, 2026 | The FBI confirmed it was investigating the claim concerning FBIJobs.gov and alleged impact to employee personally identifiable information. |
| September 23, 2026 | Reporting described samples supplied to journalists that appeared to correspond to real FBI or Justice Department personnel. The samples did not establish their source. |

ShinyHunters claimed to have obtained **2–3 terabytes** of data and to have used a new Oracle PeopleSoft vulnerability. Those figures and the proposed entry point are **actor claims**, not established findings. The group also demanded that the FBI change or remove portions of an earlier advisory about ShinyHunters’ conduct.

---

## Actor Context

ShinyHunters has been associated with large-scale data theft and public pressure on victims. The name does not necessarily identify one fixed team: Google Threat Intelligence Group tracks related activity under multiple clusters to account for changing partnerships and possible impersonation.

That history helps explain why investigators and defenders would take the claim seriously, but it cannot be used as proof of how this particular incident occurred.

In a **separate campaign** observed from May through June 2026, Google and Mandiant attributed exploitation of an Oracle PeopleSoft vulnerability, **CVE-2026-35273**, to UNC6240 (ShinyHunters). That documented campaign provides relevant context for the actor’s capabilities. **There is no public basis to conclude that CVE-2026-35273, or the same attack path, was used against FBIJobs.gov.**

---

## Incident Analysis: Evidence and Gaps

| Question | Current assessment |
| --- | --- |
| Was a claim made under the ShinyHunters name? | **Yes.** The group publicly claimed responsibility. |
| Is the FBI investigating? | **Yes.** The FBI acknowledged the claim and an active investigation. |
| Was the FBI’s broader enterprise compromised? | **Undetermined.** The FBI explicitly left open whether the point of breach was its enterprise or a third party. |
| Was employee or applicant data taken? | **Unconfirmed in scope.** Reporters described apparently genuine personnel information in samples; its source and the full extent of any exposure remain unestablished. |
| Was Oracle PeopleSoft exploited in this incident? | **Unverified.** This is the actor’s claimed method. |
| Is the claimed 2–3 TB of stolen data verified? | **No.** Treat the number as an unverified actor claim. |

**Confidence statement:** High confidence in the existence of the public claim and FBI investigation; low confidence in the actor’s stated data volume and intrusion method pending technical findings.

---

## ATT&CK Mapping

A detailed kill chain for the FBIJobs.gov incident **cannot yet be mapped responsibly**. Public information does not establish initial access, persistence, lateral movement, or exfiltration methods. Assigning those techniques to this incident would imply evidence that has not been released.

The following technique is relevant **only to the separate PeopleSoft campaign documented by Google and Mandiant**:

| Technique | ATT&CK ID | Evidence and limitation |
| --- | --- | --- |
| Exploit Public-Facing Application | T1190 | Google and Mandiant documented exploitation of an internet-facing Oracle PeopleSoft component in the May–June 2026 campaign. This technique is **not confirmed** for FBIJobs.gov. |

---

## Defensive Implications

The unresolved boundary between the FBI portal and its supporting providers is a useful reminder for any organization operating a public-facing recruiting system:

1. **Map data flows and ownership.** Identify which organization or provider hosts each application component and stores applicant records.
2. **Review access to applicant and personnel data.** Limit accounts and integrations to the records they need, and log bulk access or exports.
3. **Preserve evidence across provider boundaries.** Coordinate application, identity, infrastructure, and vendor logs during an investigation.
4. **Prepare for follow-on impersonation.** If exposure is confirmed, communicate with affected people through established channels and warn them about tailored contact attempts.
5. **Investigate vulnerability claims independently.** Validate product versions, exposure, patches, and logs before assigning a CVE or attack path.

These are general defensive priorities informed by the reported scenario; they are not a claim that any specific control failed at the FBI.

---

## Collection Priorities

This profile should be updated when reliable sources establish:

- The actual point of initial access.
- Whether an FBI-managed system, a provider environment, or both were affected.
- The categories and number of records accessed or exfiltrated.
- Whether Oracle PeopleSoft was involved and, if so, which vulnerability or misconfiguration was used.
- Whether affected employees or applicants receive formal notification.
- Technical indicators or incident findings that support a defensible ATT&CK mapping.

---

## Sources

1. [FBI, “Statement on Compromise of fbijobs.gov Portal and Alleged Impact to FBI Employee PII,” September 23, 2026](https://www.fbi.gov/news/press-releases/fbi-statement-on-compromise-of-fbijobsgov-portal-and-alleged-impact-to-fbi-employee-pii)
2. [CBS News, “Cybercriminal group claims it stole FBI personnel and applicant data,” September 23, 2026](https://www.cbsnews.com/news/cybercriminal-group-fbi-data-shinyhunters/)
3. [Google Threat Intelligence Group and Mandiant, “ShinyHunters Targets Education Sector with Oracle PeopleSoft Exploit,” June 11, 2026](https://cloud.google.com/blog/topics/threat-intelligence/shinyhunters-targets-education-sector-oracle-exploit)
4. [Google Threat Intelligence Group and Mandiant, “Vishing for Access: Tracking the Expansion of ShinyHunters-Branded SaaS Data Theft,” January 30, 2026](https://cloud.google.com/blog/topics/threat-intelligence/expansion-shinyhunters-saas-data-theft)
5. [FBI Internet Crime Complaint Center, “ShinyHunters: Cyber Criminal Group Attacks Learning Management System,” May 15, 2026](https://www.ic3.gov/PSA/2026/PSA260515)

---

*This is an open-source intelligence profile based on information available September 25, 2026. Assessments may change as the investigation develops.*
