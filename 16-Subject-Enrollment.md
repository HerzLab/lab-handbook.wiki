# Subject Enrollment / Logging
@[toc](Table of Contents )

##  JEFFTRIAL
[Comprehensive Guide & Instructions][1]  
(Provided by Jefferson and very helpful!!)

Once a subject is consented to our study, we need to add them to our study.
Note:  It is required for all enrollments to be entered into JeffTrial as close to real time as possible to ensure there are no reporting issues, data discrepancies and billing errors (if your study has billable procedures).

### Lab-Specific Instructions
Once you select the relevant study (for our Memory Mapping IRB, the protocol number is 38644) in the CRA Console, select ‘Register Subject’ on the left hand side. 

Enter the subject’s MRN. (MRNs can be found in the ‘Subject Identification Log’ or the ‘Screening/Eligibility Log’).

Complete the ‘Consent’ and ‘Eligibility’ sections.
Generally, eligibility date should match the consent date.
- Subject status should change to ‘consented.’

Once the subject has been implanted, complete the ‘On Study’ section.
- On Study date is the implant date. This can be found on EPIC as well if you look through the pt’s ‘Encounters’ and read the physicians’ notes.
- Subject status should change to ‘On Study.’

Once the subject has been explanted, complete the ‘Follow-Up’ section.
- Since our study (protocol 38644) does not include any treatment given by us to the pt, you only need to fill out the ‘Subject Off-Study’ section.
    - Off-Study date should be the explant date, which can also be found on EPIC. 
    - Under ‘Explain,’ you can note that the patient was explanted.
    ‘Off Study’ reason is usually ‘Protocol-defined follow-up period completed’ if the pt had completed the experimental task. In cases where the pt was consented but did not complete the task, you can use ‘Other’ as the off-study reason.
- Subject status should change to ‘Off Study.’

<br>

## REDCap

### Branching Logic
#### Form Fields (Showing/Hiding Entire Instruments)
As of April 2025: 
- the *Daily Testing Report* and *Debrief Questionnaire* instruments are enabled only if 'Yes' is answered for 'Was data collected?' under *Patient Information*.
- the *Surgical Outcomes instrument* is only enabled if >=365 days have passed since the Phase II Explant date.

To edit the logic:
- Under 'Online Designer,' click 'Form Display Logic' and 'Edit.'
- A helpful video: https://www.youtube.com/watch?v=oFKV1TMXqgA
### Fields (Showing/Hiding Specific Fields within Instruments)

  [1]: https://one.jefferson.edu/sites/research/jcri-systems/SitePageModern/213074/jcri-systems-jefftrial-oncore-reference-documentation