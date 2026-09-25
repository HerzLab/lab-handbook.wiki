# Chapter 8: Pre- and Post-processing
@[toc](Table of Contents )

## Pre-Processing

As soon as the patient consents, ask for all imaging available on Epic through:

https://jefferson.service-now.com/sc_portal/?id=sc_cat_item&sys_id=080dffdb1b5728105b25db91dd4bcb16

If you have a T2 you should be able to segment the hippocampus

Create a Jacksheet:

https://memory-int.psych.upenn.edu/InternalWiki/index.php/Creating_a_Jacksheet

Create config files:

https://memory-int.psych.upenn.edu/InternalWiki/index.php/Creating_a_Config_file,_System_4.0

Use a flash drive to move the files to the BlackRock PC (it is now connected to the internet).

## Post-Processing

### General Information

**Annotation**: ~ 2 hours per session

**Imaging Processing**

**Segmentation** and preliminary process: ~10 minutes (but wait for ~24 h)

**Voxtool**: ~30 min

**Map CT to MRI**: a few minutes to run the code (but 2-3 h to run)

**Map electrodes** to all of the Imaging: few minutes to run the code (but 2-3 h to run)

**Localization** (for event creation): creates a Jason file that merges the electrode number and brain region together. (few sec)

- [Neurorad](https://memory-int.psych.upenn.edu/InternalWiki/index.php/Neurorad_Pipeline_v2)

### Kahana Lab Data

FIND AND REPLACE ALL THE SUBJECT CODE BELOW
Then run each paragraph as a separate entity by just copying and pasting the entire paragraph into the terminal as RAM_maint

1. Annotations
    - See [annotation guide][1].
    - See [video tutorials][2] (only video 1 and 3 are needed)
1. Run the `kahana_imaging.sh` script


### Herz Lab Data

- [Annotation Procedures](https://tjuv-my.sharepoint.com/:w:/r/personal/sxq124_jefferson_edu/Documents/Annotation%20Procedure.docx?d=w2530bf85e37f4f16a8b18dfa6865ecaf&csf=1&web=1&e=CIHYMF)
  [1]: https://memory.psych.upenn.edu/AnnotationGuide
  [2]: https://memory.psych.upenn.edu/Annotation_tutorial_video