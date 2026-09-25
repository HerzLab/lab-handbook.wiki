# Chapter 3: Clinical Testing Procedures

@[toc](Table of Contents )

# Extended Clinical Documentation
We have a separate documen t or 'handbook' for clinical testing procedures. Content includes but is not limited to: hardware components, config generation, post-processing, troubleshooting.
<br> [Here is the link.][1]

# General Responsibilities of the Study Team

please read: 3.2 General Responsibilities of the Study Team on the [OHR guidance manual][2]. 

# Physical Procedures

**Hand sanitizing procedure:** Please do not forget to sanitize your hands before and after entering a patient room.

**Door sign:** While we cannot control many factors in the hospital, it is always a good idea to let the staff know that the patient is undergoing an experiment to avoid unnecessary interuptions. Please put a sign on the door whenever the patient is participating in the task.

**Phone:** The experimenter’s phone should ALWAYS be in quiet mode. Ask the patient if they are willing to quite their phone, too, to avoid interruptions.

**Wear**: It is recommended to wear a white coat when entering patients’ rooms. Lab coats can be found in the copy room of building 901, 4th floor.

# Consent

The consent process is ideally done prior to hospital admission. Each patient is meeting their treating neurosurgeon ~3 weeks before electrode implantation. During this time, a study coordinator approach them to get their consent to participate in our study. Sasha Paglione is our clinical administrator for this consent process.

However, under some circumstances, the patient may not be able to provide consent prior to hospital admission, and should be approach while in the hospital (after electrode implantation). This is less ideal, as patients may be stressed, fatigued, or with limited attention resources after neurosurgery. Also, it will limit the amount of time we have for testing. We would take extra care to explain things in a clear, day-to-day language under these circumstances.

To complete the consent process, the research staff should be listed on the IRB and get the required training by Dr. Herz. Dr. Sperling can also deliver the consent if needed. The general guidelines, though, are to make the patients know that they are in good hands, that they’re well-being is in our best interest, and that they can always opt out from the experiment without any negative consequences. Their clinical care does not depend in any way upon their consent to testing, and even if they consent, they can always decide to stop or not participate in the first place. 
Note: The electrical stimulation we deliver (0.7 mA) is about 10 times lower that that delivered for clinical reasons, and thousands of times lower that the one running through the wall. We can’t say that the risk is zero, but it is basically nonexistent. However, there’s always a chance of producing a seizure – but that’s the reason that the patients are there, and the clinical staff is always there to provide assistance. Patients can choose to opt out of the stimulation part of the study, or from the questionnaire part (even though those are exactly the same as those delivered during their routine neuropsych evaluation). 

The signed consent form should be photo-copied. The subject will get the photocopy and the physical consent will be stored in the epilepsy research room, with Sarah Johnson. (Alternatively, two consents can be signed, and one handed to the patient. Either way, the patient should have a signed copy that proves they took part in the study).
The photocopy of the signed consent will be saved in a password secured folder, available for designated lab members.

**Important Note:** *Testing cannot begin until the patient recieved a copy of the consent form. Please ensure you bring it with you upon the first testing session.*

# Adverse Events and Safety Reporting
As part of our lab’s commitment to safe and ethical human research, it is essential that all team members understand how to identify, document, and report adverse events (AEs) and related safety concerns in accordance with IRB policy.

## Definitions
- **Adverse Event (AE):** Any medical occurrence during a study, whether or not it is related to the intervention. This includes new illnesses or injuries and any change in the intensity or nature of a pre-existing condition.

- **Serious Adverse Event (SAE):** An AE that is life-threatening, results in hospitalization or persistent disability, or requires intervention to prevent permanent damage.

- **Unanticipated Adverse Device Effect (UADE):** A serious health risk related to the device that was not previously identified.

- **Unanticipated Problem (UAP):** An unexpected event posing risk to participants or others, even if it doesn’t meet AE criteria.

## Documentation & Reporting Requirements

For each event, regardless of severity, notify Noa of the event as soon as possible and record the even in as much details as possible. The following information should be included in the documentation:

- Severity grade

- Start and end dates/times

- Relationship to study intervention (Definitely Related/Probably Related/Unrelated). This should be determined with a fellow/attending neurologist.

- Whether the event was expected

- Action taken 

- Whether the event qualifies as serious

The documentation should be signed by Noa and saved under the designated study safety folder.

## Reporting Protocol
- All SAEs must be reported to the PI (Noa Herz: noa.herz@jefferson.edu) within 24 hours of awareness. CC Dr. Sperling.

- SAEs must be submitted via the eSAEy system; UAPs via the eazUP system.

- If the event is unresolved when first reported, an updated report must be submitted upon resolution.

- Maintain logs of all AEs, SAEs, and UAPs.

## Protocol Deviations
Notify the PI if the research protocol is not followed. Document:

- Who deviated, what occurred, when and how

- Impact on the participant or study

- Root cause analysis

- Complete and submit a Deviation Form to the IRB (if applicable, after consultation with Noa)

- Deviations that increase participant risk, affect data integrity, or compromise subject rights must be reported to the IRB.



# BrainLab computer at the EMU (Hospital of Neuroscience)
Previously, a designated computer at the EMU (near the EMU entrance) was used for choosing stimulation sites using BrainLab. the computer password: Brainlab!10 (located underneath the computer)

Recently, the Brainlab has moved to an online server. This can be accessed [here][3]. Only two people can work on this at the same time, so it's crucial to exit the program when you're done and to use the program after work hours (after 6 pm and before 8 am). Currently, only Noa has access to this server. 
See here for [walkthough on using the server][4].
And here for a [video explaining how to use it for visualization][5] purposes. 
 
**Imprtant Note:** 
DON'T save your work before exiting to ensure you did not change the patient montage by accident.

# Retrospective analyses through chart reviews
Sometimes, instead of collecting new data, we may want to conduct a systematic review of existing medical records. This approach can save time and resources while leveraging rich clinical datasets already available.

At Jefferson, several data resources are available to support this kind of research. You can explore them [here][6].

Among these tools, SlicerDicer is the only platform embedded directly within EPIC that allows study teams to create datasets. It is a user-friendly tool for generating de-identified patient cohorts and exploring trends.

However:

- By default, most users only have access to de-identified data.

- To view PHI (Protected Health Information) or create identified datasets, you must submit a data access request through [this link][7]. 

## Large Language Models (LLMs) and AI-Assisted Data Extraction

Artificial intelligence (AI) and large language models (LLMs) are increasingly used to support research activities. Because our work involves clinical data, AI tools must be used carefully and in accordance with Jefferson policies, IRB requirements, and applicable data-protection rules.

Approved AI Platforms

A Jefferson team has been established to help researchers develop and use AI safely with clinical data.

Microsoft Copilot is the designated AI platform available to Jefferson researchers. However, Protected Health Information (PHI should not be entered into Copilot unless the specific configuration being used has been explicitly approved for PHI. In particular, if Internet access cannot be disabled or otherwise controlled, PHI must not be entered into the platform, as information could potentially be transmitted outside the approved Jefferson environment.

#### When in doubt, do not enter PHI into an AI tool. Consult with the appropriate Jefferson team before proceeding.

## Automated Extraction of Information from EPIC

AI-assisted tools can potentially be used to extract structured information from patient charts in EPIC. Jefferson provides a Jefferson data request form for this purpose:

[](https://jefferson.service-now.com/esc?id=sc_cat_item&table=sc_cat_item&sys_id=796933dcdb911b4081a4b3d0ef961981)

Before submitting this request, however, the proposed use of AI for clinical-data extraction must be explicitly covered by an approved IRB protocol. The IRB should describe the intended use of AI for extracting information from patient records.

For projects using this workflow:

Zhe Chen (Zhe.Chen2@jefferson.edu) should be added as a collaborator on the relevant IRB.
The IRB should specify that Zhe will assist with the AI-assisted data-extraction component of the project.
Do not begin extracting or processing PHI using an AI-based system until the appropriate IRB approval and institutional requirements are in place.

## Training in Jefferson's AI Infrastructure

Zhe's team has developed an AI platform for use within Jefferson that may be available for research projects involving clinical data. Lab members may have the opportunity to receive training in this platform.

This should be viewed as a substantial training commitment, rather than a tool that can be learned through a short tutorial. Training may involve:

Regular attendance at meetings with Zhe's team
Learning how to formulate and execute queries for clinical data
Learning SQL for structured data extraction
Understanding the appropriate use and limitations of AI-assisted clinical data extraction
Developing workflows that can be reproduced and documented by other members of the lab

#### Data security and careful validation are essential. AI-generated or automatically extracted information should not be assumed to be correct; extracted data must be reviewed and validated before being used in research analyses.


  [1]: https://tjuv-my.sharepoint.com/:w:/g/personal/nxh177_jefferson_edu/EXZQzvULNmNPs3PV-OSVPDwB8e1ajs6qzL6gA6GOolZZ8g?e=5skxF8
  [2]: https://research.jefferson.edu/content/dam/academic/research/human-research/policies-and-procedures-manual/JOHRP%20Policy%20and%20Procedures%20Manual_20241001.pdf
  [3]: https://elementsdbs.jefferson.edu/AppPortal/Login.aspx
  [4]: https://tjuv-my.sharepoint.com/:p:/r/personal/nxh177_jefferson_edu/Documents/Dropbox/Jefferson_asst_prof/Admin/JeffResources/BrainLab%20Walkthrough.pptx?d=wde7872798cd048e8b76041993d29fcd0&csf=1&web=1&e=iTYBls
  [5]: https://tjuv-my.sharepoint.com/:v:/r/personal/nxh177_jefferson_edu/Documents/Dropbox/Jefferson_asst_prof/Admin/VideoTutorials/BrainLab/Noa_Shiqi_Aug2025/Visualizing_electrodes_location.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=sZ2aYg
  [6]: https://research.jefferson.edu/resources/data-driven-platforms.html
  [7]: https://jefferson.service-now.com/esc?id=sc_cat_item&sys_id=796933dcdb911b4081a4b3d0ef961981&sysparm_category=5896696cdb9d6b406d31892a489619a3