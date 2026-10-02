# Copying Archived EEG Data from NK NeuroWorkbench to Turing

Older EEG recordings may be archived on a separate Nihon Kohden server. The **EDF Converter may fail when run directly on archived recordings**. The workaround is to first make a temporary copy of the desired recordings to a shared drive, then run the EDF Converter on the copied recordings.

> **Important:** Temporary copies on the shared drive and local NeuroWorkbench computer should be deleted after the EDF files have been successfully uploaded to Turing. Deleting NK data may require an EEG tech password.

---

## 1. Access the NK review computer

1. Open **Citrix** through VMware remote access.
2. Open **Radmin Viewer**.
3. Scan for active Radmin computers.
4. Use **View** mode first to make sure the computer is not currently being used by clinical staff.
5. Connect using **Control Remote Computer**.
6. Use a **review computer (`rev01`)**, rather than a clinical acquisition computer.

---

## 2. Add the EDF Converter button if it is missing

The EDF Converter may need to be added to the **Data Manager** option buttons before it appears.

1. Open **NeuroWorkbench Settings**.
2. Go to **Option Button Functions**.
3. The default selection may be **Workbench**.
4. Change the target from **Workbench** to **Data Manager**.
5. Under **Data Manager**, select an unused option-button position.
6. Add/select **EDF Converter** for that button.
7. Click **OK** or **Apply** to save the change.
8. Return to **Data Manager**. Reopen or refresh NeuroWorkbench if necessary.

The **EDF Converter** button should now appear in Data Manager.

> If **EDF Converter** is not available in the list or the settings cannot be changed, ask an EEG tech or system administrator.

---

## 3. Try EDF conversion directly first

For recordings that are still online:

1. Open **NeuroWorkbench → Data Manager**.
2. Search for the patient.
3. Select the desired EEG recording(s).
   - Hold **Shift** to select multiple recordings.
4. Click **EDF Converter**.
5. Choose a temporary local destination folder, for example:

   ```text
   C:\Users\jccnk02\Downloads\R1108J\clinical_eeg
   ```

6. Start the conversion.

If the recording is archived and EDF Converter fails, use the copying procedure below.

---

# Archived EEG recordings

## 4. Copy the archived recordings to the shared drive

In **NeuroWorkbench → Data Manager**:

1. Find the archived patient/recording.
2. Highlight the recording(s) you want to export.
3. Click the large **Copy** button on the right side of Data Manager.
4. Select a temporary shared-drive folder.
5. **Do not check `Add to database`.** These are temporary copies used only for EDF conversion and should not be added to the NeuroWorkbench database.
6. Confirm the copy operation.

Use a clearly named parent folder, for example:

```text
Herzlab_sEEG_recording_copies
```

NeuroWorkbench creates its own Nihon Kohden folder structure underneath the selected folder, for example:

```text
Herzlab_sEEG_recording_copies
└── NKT
    └── EEG2100
        ├── AA221AP.IMG
        ├── AA221AP.PTN
        ├── AA221AQ.IMG
        ├── AA221AQ.PTN
        └── ...
```

**Do not manually move or reorganize files inside `NKT\EEG2100`.**

---

## 5. Find the copied recordings in NeuroWorkbench

After the copy finishes:

1. Return to **Data Manager**.
2. At the upper left, under **Mode**, select:

   ```text
   Browse...
   ```

3. Navigate to the shared drive.
4. Select the **parent folder that contains the `NKT` folder**.

For example, select:

```text
Herzlab_sEEG_recording_copies
```

Do **not** select:

```text
Herzlab_sEEG_recording_copies\NKT
```

or:

```text
Herzlab_sEEG_recording_copies\NKT\EEG2100
```

or an individual `.IMG`, `.PTN`, or other NK file.

5. Click **OK**.

NeuroWorkbench should recognize the `NKT\EEG2100` structure below the selected folder and show the copied recordings in the center data list.

---

## 6. If the copied recordings do not appear

Check the search/filter fields on the left side of Data Manager.

If a patient name, ID, or date from your previous search is still entered, the center panel may show:

```text
List (Filtered)
```

and the copied recordings may appear to be missing.

Do the following:

1. Click **Clear** to remove the previous patient/search filters.
2. Click the green **Refresh** button near the upper-left corner.
3. Wait for the copied recordings to populate.

The usual sequence is:

```text
Browse...
→ select Herzlab_sEEG_recording_copies
→ OK
→ Clear
→ Refresh
```

---

## 7. Run EDF Converter on the copied recordings

Once the copied recordings appear:

1. Highlight the desired recording(s).
2. Hold **Shift** to select multiple recordings if needed.
3. Click **EDF Converter**.
4. Select a temporary local output folder, for example:

   ```text
   C:\Users\jccnk02\Downloads\R1108J\clinical_eeg
   ```

5. Run the conversion.

The converter may create date-specific subfolders, for example:

```text
clinical_eeg
└── 12302015-12312015
    └── AA2221AR.edf
```

Keep the entire `clinical_eeg` folder structure when uploading to Turing.

---

# Uploading the converted EDF files to Turing

## 8. Identify the subject folder on Turing

For Kahana subjects, the raw-data structure is:

```text
/groups/nxh177-lab-herzlab/raw_data/kahana/subjects/<SUBJECT_ID>/
```

Example:

```text
/groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J/
```

You can confirm the destination on Turing with:

```bash
cd /groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J
pwd
```

---

## 9. Copy `clinical_eeg` from Windows to Turing

From **PowerShell** on the NeuroWorkbench computer, run:

```powershell
scp -O -r "C:\Users\jccnk02\Downloads\R1108J\clinical_eeg" sxq124@turing-login-pa-001:/groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J/
```

- `-r` recursively copies the folder and everything inside it.
- `-O` forces the legacy SCP protocol, which may be necessary for the Turing `/groups/...` filesystem.

After the transfer, the data should be located at:

```text
/groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J/clinical_eeg/
```

---

## 10. Verify the upload

On Turing:

```bash
ls -lh /groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J/clinical_eeg
```

To check the total size:

```bash
du -sh /groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J/clinical_eeg
```

Confirm that the expected EDF files are present before deleting any temporary files.

---

## 11. Troubleshooting Turing permissions

If SCP reports:

```text
Permission denied
```

check the subject-folder permissions:

```bash
ls -ld /groups/nxh177-lab-herzlab/raw_data/kahana/subjects/R1108J
```

To inspect all subject-folder permissions:

```bash
cd /groups/nxh177-lab-herzlab/raw_data/kahana/subjects
ls -ld */
```

A cleaner view is:

```bash
stat -c "%A  %U  %G  %n" */
```

To list only folders that are **not group-writable**:

```bash
find . -maxdepth 1 -mindepth 1 -type d ! -perm -g=w -printf "%M  %u  %g  %f\n"
```

If a folder still belongs to an old user/group, contact the HPC administrator and request that the appropriate Herz Lab write group be assigned.

---

# Cleanup

After confirming that the EDF files are safely stored on Turing:

1. Delete the temporary EDF files from the local NeuroWorkbench computer.
2. Delete the temporary copied NK recordings from the shared-drive copy folder.
3. If NK deletion requires a password, ask an EEG tech to delete the copies.

Keeping all temporary copies under one clearly named folder such as:

```text
Herzlab_sEEG_recording_copies
```

makes cleanup easier and reduces the chance that temporary patient data is left behind.

---

## Quick reference

```text
Find archived recording in Data Manager
        ↓
Copy recording to shared drive
        ↓
DO NOT check "Add to database"
        ↓
Data Manager → Browse...
        ↓
Select parent folder containing NKT
        ↓
Clear old filters
        ↓
Refresh
        ↓
Select copied recording(s)
        ↓
EDF Converter
        ↓
Save to local clinical_eeg folder
        ↓
scp -O -r clinical_eeg → Turing subject folder
        ↓
Verify upload
        ↓
Delete temporary local/shared-drive copies
```

