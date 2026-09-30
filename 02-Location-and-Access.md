# Location and Access

@[toc](Table of Contents )

## Location
### Address

Our main offices are located in the Curtis Building (1015 Walnut st., Philadelphia, PA 19107), on Floor 7, Room 709.

Our space is shared with other reesrachers - currently, Berry Rovner and Joe Tracey. Inquiries about space allocation can go to Megan Kelly (from the Rovner lab). She can also add you to the conference room (711) calendar, called: “Curtis 711 Conference Room”.

Data collection is done one block away -  on the Hospital of Neuroscience (Walnut and 9th), 7th floor.
### Access Codes

- Main offices at Curtis; Ask us for the code.
- Curtis, conference room; Ask us for the code.

- The Epilepsy Monitoring Unit (EMU) at the hospital of neuroscience; Ask us for the code.



## IS&T Requests

To get access to various resources (from IRB Training to a Box account), you will have to submit a request to Jefferson’s IS&T.

To file a request through the Service Portal’s Solution Senter, choose the form option most relevant to what you need. Keep the automatically designated approver unchanged (should be Noa). If you are unable to find a specific form that is relevant, choose the “Other Request” form or call the number (available 24/7) listed below.

Service Portal: https://jefferson.service-now.com/sc_portal

Phone number: (215) 503-7975

**Note: Tyler Buck (215-503-7204) might be able to assist with creating a log-in for your new computer.

## Important Accounts to Create

A key part of your onboarding process is gaining access to the platforms essential for your work and receiving the necessary training to use them effectively. Please review the following section and identify which platforms and tools are relevant to your role.

If you’re unsure about any components, don’t hesitate to ask questions or consult with a lab member. The onboarding process may take a few days (or more), but don’t worry - you’re not alone, and this effort will set you up for your remaining time at the lab!

### Creating a Log-In for Jefferson Mac Devices (e.g., task computer).

Please proceed with the following steps to add an additional user on your Mac.

**Note: Please be sure that the device has an active ethernet connection. If on a MacBook, please connect the device to a Jefferson registered ethernet adapter. If using an iMac, make sure the device is hardwired to an active ethernet port.

- Have any User that has an account on the Mac already, sign in with their credentials (If the only account on the device is the “isntadmin”, please submit an IS&T ticket to add an additional user.)

- Once logged into an account, log out of the account by going to the Apple Logo at the top left, and select “Log Out”

- After logging out of an account, you should be presented with Windows Workspace One login, pictured below. The new user should now take over the rest of the instructions. The new user will enter in their campuskey@jefferson.edu Click next afterwards.

- Enter your campus key password and click “Sign in” You will be prompted to enter in your Microsoft Entra password. This will be the same as your campus key password. Afterwards, click “Log in.” =IMPORTANT: DO NOT SKIP THIS STEP OR ELSE YOU CANNOT LOGIN TO THIS ACCOUNT.

- Now your account will begin to create itself. Wait until you are presented with your Desktop. Once your Desktop and all login items load, click on the Jefferson logo at the top right, and select “Self Service” from the drop down menu.

- Once the Application “Self Service” launches, click on “macOS Monterey” on the left side. Then click on “Filevault” on the right. This will begin to encrypt your local account and add it to Filevault User.

- Afterwards, you will see a few prompts. The first one, will be the encrypt button. Go ahead and click “Encrypt” on the popup.

- Then click “Allow” to allow JAMF (our mac management software) to make changes.

- Finally, you should see the following popup/loading bar. Once it is finished your Mac will automatically reboot and you’ll be able to sign in now using your campus key and password, or by clicking on your account.



## Lab Remote Servers

### Shared Drive
Our lab uses a secured server (shared drive) to store data and other documents that contains PHI. You will need to request access to our lab server through IS&T. You can access the server remotely only if you also file a request for a VPN through IS&T (https://jefferson.service-now.com/esc?id=sc_cat_item&sys_id=1c13bb201b95b95063a6ed7b2f4bcb90&table=sc_cat_item&searchTerm=Horizon%20VDI).

Otherwise, if you are connected to a Jefferson WIFI (i.e., working from campus):

#### For Mac:

    1. To connect, open Finder, choose Go -> Connect to server.

    2. Input the following address: smb://tjh.tju.edu/shares/herzlab_server

    3. Username: tjuh-mst\campus-key

    4. Password: campus-key password

#### For Windows:

    1. Open File Explorer from the taskbar or the Start menu, or press the Windows logo key + E.

    2. Select This PC from the left pane. Then, on the Computer tab, select Map network drive.

    3. In the Drive list, select any letter that is available and that you prefer ®

    4. In the Folder: \tjh.tju.edu\shares\HerzLab_Server

    5. To connect every time you log on to your PC, select the Reconnect at sign-in check box.

    6. Select Finish.

### HPC - High Performance Cluster ### 
Our lab also use a high Performance cluster (HPC) - a system of interconnected computers, or nodes, that work together to enable us to run data analyses that would be too time-consuming for a single computer.
   
Access is managed through a set of user groups:

* **HERZ_LAB** gives you access to the herz-lab folder *(all members should be added to this group)*
* **HERZ_ADMIN** gives you write access to the lab wide software, like conda. *(Only programmers should have write access to this group)*
* **HERZ_IRB_<protocol>** gives you read and write access to that protocol's raw data.
    * **HERZ_IRB_ESMNP** stands for IRB# 2023-2484: 
Electrophysiological Studies of Memory in Neurosurgical Patients. 
    * **HERZ_IRB_MEMES** stands for the Penn protocol that has been transferred to Jefferson. 



To use the HPC, you must first request access through Jefferson's Information Systems & Technology (IS&T) portal:

Please use this link to gain access to the Turing HPC https://jefferson.identitynow.com/ui/d/request-center/requesting-for

Instructions can be found [here](https://tjuv.sharepoint.com/sites/ScientificComputing/SitePages/Create-a-Turing-HPC-Account.aspx?csf=1&web=1&e=Sccbfc&xsdata=MDV8MDJ8U3BlbmNlci5EaW1vbkBzdHVkZW50cy5qZWZmZXJzb24uZWR1fGYzZDhkZjk1YTA5MjQ3YWRhZTc2MDhkZjFlNjVlMTU5fGVkNGNmOTc2OWI5MjQwMTBhMGI3YTcyMjJiYTZjZGVmfDB8MHw2MzkyNjMwOTUwODM1MzAxODl8VW5rbm93bnxUV0ZwYkdac2IzZDhleUpGYlhCMGVVMWhjR2tpT25SeWRXVXNJbFlpT2lJd0xqQXVNREF3TUNJc0lsQWlPaUpYYVc0ek1pSXNJa0ZPSWpvaVRXRnBiQ0lzSWxkVUlqb3lmUT09fDB8fHw%3d&sdata=bkxhU01jMUdjZlcrM1VDU25hZDQveUFCbU5nWnpvaXR0L3gycnFxWG1Odz0%3d&SafelinksUrl=https%3a%2f%2ftjuv.sharepoint.com%2fsites%2fScientificComputing%2fSitePages%2fCreate-a-Turing-HPC-Account.aspx)
In the request, be sure to specify access to the following shared directory:
    

> /oceanus/collab/herz-lab

   
You should also **specify access to the group** you need to be added to:

    

> e.g., the HERZ_LAB and HERZ_IRB_ESMNP group.

Once your access is approved, you can follow the guidelines in the Oceanus chapter of this handbook for working with our lab's data and scripts on the cluster.


### Nihon Kohden (NK) Neuroworkbench for Clinical EEG

*This is needed only for lab members working with the clinical EEG (and not the EEG collected via our designated research system). Ask Noa is unsure if you need access.*

This is the system storing the clinical EEG - where all hospital's EEG data are routinely stored. You need to request permission to access this system.

#### opening NK NeuroWorkbench

1. Go to https://login.jefferson.edu .

2. Make sure you have VMware Horizon installed on your computer. [See here for details][2].

3. Open Horizon VDI (instructions in link above) using Workspace One (right click, using web browser) or the desktop client.

4. Go to TJUH Intranet. Choose Citrix:
- You should be able to see the Nihon Kohden NeuroWorkbench. If you can’t see it, you need to ask for access permission through IS&T.

#### accessing the server in vmware

Instructions:
- Connect to the VMWare

- Click the Windows button, and then click Documents on the left hand side

- Go to 'This PC' and access \tjh.tju.edu\shares

- Scroll down to HerzLab_Server or search for it in the top right search bar. You should be able to then access the share drive while on the VMWare environment.

If you are working remotely, you have two options for accessing the server:

1. Requesting a Cisco VPN access from IS&T:
https://jefferson.service-now.com/sc_portal?id=sc_cat_item&sys_id=8554ce401bcab4505b25db91dd4bcb85&sysparm_category=6d944ac01b0eb4505b25db91dd4bcb62

2. Using VMware Horizon Client to use a remote desktop located in Jefferson. You will need to computer’s info to use this remote access.

#### Copying data from NK Neuroworkbench to our cluster

Got to Citrix on VMWare remote access.
Access the "Radmin Viewer" application.
- Scan for active Radmin folders in the current server.
- View remote screens for computers with the check symbol.
- Go to 'control remote computer' mode on a device that is not currently being used by staff (as you have checked in view mode). *Note*: use the rev01 system (rev for review), rather than a clinical system. This is the EMU computer where the physicians review patients' data.

Use a folder in the Documents folder of the local device (create one if there isn't one present).
- using the shift key, you can select multiple EEG data recordings (including video) of a patient. Click the "EDF Converter" button on the bottom of the screen to download the files. Make sure to select the previously mentioned local folder as the destination.

Using Command Prompt, copy over the data downloaded into the local folder to our cluster. The command should look something like this: 
```
scp -r /Users/jhnnk02/HerzLab campus-key@hpc-compute-node01pa.jefferson.edu:oceanus/collab/herz-lab/raw_data/herz/iEEG/ExampleSubject/raw_clinical
```
<br>

*Important*: After copying the data to our server, delete the data from the local computer. 

The data for older subjects are archived on a separate server. The EDF Converter fails for recordings with this archival status. The solution Riley DeHaan found in consultation with Tania Allen from Nihon Kohden Support was to copy the desired recordings and then run the EDF Converter tool on the copies:
- Select/highlight the files in NK Workbench or Data Manager to copy. Click the large “Copy” button on the right side of the NK Workbench / Data Manager screen. Select a share drive location and confirm the copy operation.
    - These copies should be deleted after use. Keep all copies for a given project in a well-named overarching parent folder, e.g., Herz_clinical_sEEG_recording_copies (and within that folder, a subject-specific subfolder, e.g., M1019/) to make deletion simple and to prevent files from getting lost.
- Find and select the copied files in the selected drive. Run the EDF Converter function as usual.
- Tell the EEG techs to delete the copies after the EDF conversion process and any subsequent data uploads to Noa’s server. Deleting NK data requires a password that only the EEG techs have.

#### Contacts
- Nate Cerota - Nihon Kohden's local Account Executive: nathan_cerota@nihonkohden.com
- NK Tech Support: NeurologyTechSupport@nihonkohden.com

<br>



### Asana & Slack

Our lab uses Asana for task management. Besides email, our lab uses Slack for quick communication. Please read the communication section (under On-boarding) to join this platform (or ask Noa to send you an invite for these platforms to your Jefferson email).

You can sync Asana with your Gmail calendar if you desire. For instructions: https://www.techrepublic.com/article/asana-sync-google-calendar/

### Box 
*Needed only for those working with people outside of Jefferson*

Some of our lab’s files are in a shared Box. First, request a Box account through the IS&T Service Portal. Once your request is approved, you can accept Noa’s invite to Box to your Jefferson account.

Once you have access, you can go to jefferson.box.com.

### REDCap

*Needed only for people collecting data or involved in entering patients information.*

Our lab uses REDCap for data collection and logging important information relevant to our experiments and participants. Once you have access to REDCap, someone in the lab can give you access to our REDCap projects.

Go to https://redcap.jefferson.edu/

Click “Request REDCap account here.”

Complete and submit the required survey.

You should get a confirmation email as well as a request to complete the “REDCap User Terms and Conditions form” in your Outlook inbox.

After some time, you should receive an email with a link to log in. Use your Jefferson campus key and campus key password.

RedCap Tips and Tricks sessions are done by Jefferson REDC team and are precorded and posted at the following link: https://redcap.jefferson.edu/surveys/?s=LTXR7XTDJ4TDRLEL

### Github
All of the lab's code base should be uploaded to Github. If you are using code in your work (very likely that you do!) you should open a github user and ask Noa to add you the the lab's Github account.

https://github.com/HerzLab

All codes should be accesible and fully updated on Github.
 - See Code Handling chapter for more information.

### Interfolio 
*Only if needed - usually for managers*

Contact person:

interfolio@jefferson.edu / Ryan Halfpenny

## IRB

### Being Added to the IRB
#### Necessary Documents
Human Subjects Protection training through CITI is required of **all lab members who are: written on our IRB protocol, are involved in data collection, entering patients data, or are involved in data analysis.**

Jessica Rinaldi can help you decide which trainings are needed according to your responsibilities at the lab. 
**You can not start working until you have your required trainings completed and the certificates shared with the lab!**

Please send all completed certificates and requested documents to Noa Herz and Jessica Rinaldi:
<br>*[INSTRUCTIONS OF WHICH DOCUMENTS AND FILES MUST BE SENT TO JESSICA ARE FOUND IN THIS FOLDER][3]* 

#### What iRIS Training is Necessary? If at all?
*[LINK THAT EXPLAINS WHAT iRIS TRAINING IS NECESSARY (IF ANY) TO BE ADDED TO OUR IRB, DEPENDING ON PERSONNEL TYPE.][4]*

### iRIS Access/Training

After attaining and sending the required certificates/files, you will need access to iRIS, the Jefferson electronic IRB submission system. Please complete training per the attached instructions: https://research.jefferson.edu/clinical/personnel/human-research/iris-access-resources.html

#### Assign yourself the iRIS learning module in “My Learning” (instructions in link above).

- Login to ONE Digital Workplace.

- Click on My Learning.

- Click View My Learning.

- Under Find Learning, search iRIS e-IRB Training

- Important: In order to have full access to iRIS you must complete the course AND the survey. Once you complete the course, the survey will be in your overdue section.

- Once you complete both the Training and Survey in MyJeffHub, you will receive access within 24-48 hours.

- Complete the learning module.

- Submit a request for an iRIS account through IS&T.

### Further IRB-related Information

IRB - Review the information on the Office of Human Research website: https://research.jefferson.edu/clinical/personnel/human-research.html about what is required to submit a new study to the IRB. Please note that forms available under IRB Forms & Submission Materials are mostly for reference only and are not the final submission forms, as the application is to be completed in the iRIS electronic IRB system. These forms, however, do help you to gather and organize most of the information you will need for the application, so you may want to use them to prepare.

IRB forms can be found at: https://research.jefferson.edu/clinical/personnel/human-research/irb-forms.html

The department requires Jessica Rinaldi to also be added to the IRB submission as a regulatory coordinator in order to track departmental studies

** Deadlines for IRBs are listed in the lab’s Google calendar (called Jefferson Herz Lab) and on Asana. Renewals should be submitted at least 45 days prior to IRB termination date.

There are several ways to perform tasks in iRIS. There are standard workflows for many of these in: https://research.jefferson.edu/clinical/personnel/human-research/iris-access-resources/iris-workflows.html

Kyle Connor (kyle.conner@jefferson.edu) is a good contact for questions about IRB.

### JeffTrial

*Needed only for clinical staff*

Jefferson uses the JeffTrial platform as a clinical trial management system.  All consenting studies require a record to exist in JeffTrial.

All JeffTrial processes, including a quick overview video of key workflows located under the general section, can be found on the [JCRI JeffTrial resource site][5].

A JeffTrial was likely already created to whatever research project you are working on. If not, you should create a requests on IS&T for "JeffTrial Support Request". However, this needs to be communicated in advance with Noa.

### Other recommended training resources for conducting research studies at Jefferson.
Each link takes you to recorded educational sessions about specific topics covering the Jefferson systems and policies regarding research, as well as some best practice and research coordinator-oriented topics. They are not necessarily all relevant, but some of these may be a good resource:

- https://jam8.sapjam.com/groups/fs3n58avONrvAxTyQQGySm/overview_page/gTN97deJJGTPUqLHK8fpdd

- https://jam8.sapjam.com/groups/fs3n58avONrvAxTyQQGySm/overview_page/LoxUmIZMgIzp7J1304Z5C1

### OSF lab handbook
If you would like to have editing access to this handbook, you will first need to create an OSF account. Ask one of the lab members to then add you to this project as a contributer. 


  [1]: https://jefferson.service-now.com/esc?id=sc_cat_item&sys_id=92da47841b54f45063a6ed7b2f4bcb2e&sysparm_category=452382c01b5cb45063a6ed7b2f4bcbf4&catalog_id=e0d08b13c3330100c8b837659bba8fb4
  [2]:chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://www.jefferson.edu/content/dam/academic/skmc/clinical-experience/resources/Horizon-VDI.pdf
  [3]: https://tjuv-my.sharepoint.com/:f:/g/personal/nxh177_jefferson_edu/EnK1G7ggvxZJvd1z9I2hjoUBr1l-s0UqrHXXqmwjmltAjw?e=S0ohpI
  [4]: https://tjuv-my.sharepoint.com/:w:/g/personal/nxh177_jefferson_edu/EehZxRdKYyFJv3egxs0AKd4BHfNZJe2R6vjzBIMUzw35IQ?e=tXql9k
  [5]:https://one.jefferson.edu/sites/research/jcri-systems/SitePageModern/213074/jcri-systems-jefftrial-oncore-reference-documentation