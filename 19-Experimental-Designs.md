# Experimental Designs

Our lab’s experimental design philosophy is guided by a common goal: to understand how memory is formed, retrieved, and modulated in the human brain.

While many of our paradigms were developed under the DARPA Restoring Active Memory (RAM) program, we continue to refine and extend these designs through novel experiments developed within the Herz Lab. Each task is intended to probe a distinct aspect of human memory — from associative encoding to spontaneous retrieval and spatial context reconstruction.

# 1. DARPA RAM Experimental Paradigms

The DARPA RAM program (Restoring Active Memory) was a large-scale, multi-site effort, led by the Kahana lab at UPenn, aimed at developing neurotechnologies to restore memory function following brain injury or disease. Many of the behavioral paradigms we use originate from this program. The dataset obtained from the DARPA RAM are accessible though Rhino - a server maintained by the University of Pennsylvania. 

Below is an overview of the primary experimental designs collected:

## Treasure Hunt
[TH1 Task Design v1.0.pdf][1]
 
Subject navigates to and recalls the locations of objects in virtual space. There are 5 blocks of 8 trials each (full session = 40 trials). Subject “opens” 4 chests per trial (2-3 contain an object). “Shell-game” distractor task before the recall phase. Subject assigns a confidence measure before recall. The timer bonus provides an incentive to navigate and respond promptly. Scoring depends upon accuracy, confidence measures, distractor performance, and speed.
*Objective:* To determine biomarkers of human spatial memory.


## Parameter Search (PS)

 [PS_original_design_20150708.pdf][3]
 
Subject sits quietly (resting state) while stimulation at different parameters are launched. 
*Objective:* To investigate how various parameters of charge balanced stimulation affect the physiology of the brain.


## Parameter Search (PS) 4-5
 [PS4-PAL5 DesignDoc.pdf][2]
 
Subjects see 6 pairs of words, do a math distracter, then are shown one half of each pair and asked to verbally provide its match. They repeat this 25 times to complete the experiment. Run via the System 2.0 hardware rig.
Objective: To evaluate the effect of closed loop stimulation on memory during the encoding phase of an associative memory task.

## Paired Associates (PAL)
[PAL1-2 Design.pdf][5]
 
Subjects see 6 pairs of words, do a math distracter, then are shown one half of each pair and asked to verbally provide its match. They repeat this 25 times to complete the experiment.
*Objective:* To determine biomarkers of cued recall in human memory.


## Paired Associates 3 (PAL3)
[PAL3 Task Design v1.0 signed.pdf][4]

Subjects see 6 pairs of words, do a math distracter, then are shown one half of each pair and asked to verbally provide its match. They repeat this 25 times to complete the experiment. Run via the System 2.0 hardware rig.
*Objective:* To determine whether closed-loop stimulation can enhance cued recall in human memory.

## Free Recall (FR)
 [1.0 RAM FR1-2 Design.pdf][7]
 
Subjects see a 12-word list, do a math distracter, and say out loud all the words they can remember from the most recent list in 30 seconds. The words within the list selected randomly. 20 of the 25 lists are "stimulation" lists, in which pairs of words are stimulated at up to 1.5 mA of current, 50 Hz, for 4.6 sec of stimulation at a time. Stimulation occurs during encoding (in alternating two-word blocks).
*Objective: * To determine whether stimulation of certain categories can enhance human memory.

## Categorized Free Recall (catFR) 2
 [FR2-catFR2 Methods Summary (updated in 2021 from google doc).pdf][8]
 
Subjects see a 12-word list, do a math distracter, and say out loud all the words they can remember from the most recent list in 30 seconds. The words within the list are grouped into three semantic categories. 20 of the 25 lists are "stimulation" lists, in which pairs of words are stimulated at up to 1.5 mA of current, 50 Hz, for 5 sec of stimulation at a time.
*Objective:* To determine whether stimulation of certain categories can enhance human memory.

## Free Recall 3 (FR3)
 [FR3 Task Design v1.0.2.pdf][9]
 
Closed-loop stimulation task, in which stimulation is driven by a biomarker file derived from FR1 2.0 data. Subjects see a 12-word list, do a math distracter, and say out loud all the words they can remember from the most recent list in 30 seconds. They repeat this 25 times to complete the experiment. 
*Objective:* To determine whether closed-loop stimulation can enhance human memory.

## Free Recall 4 (FR4) and catFR4
 [FR4 CatFR4 Task Design v1.0.2.pdf][6]
 
Open-loop version of FR3 (or catFR3), in which stimulation parameters are selected based on prior data but stimulation is random. Subjects see a 12-word list, do a math distracter, and say out loud all the words they can remember from the most recent list in 30 seconds. They repeat this 25 times to complete the experiment. 
*Objective:* To determine whether guided stimulation can enhance human memory

## Categorized Free Recall 5 (catFR5)
 [CatFR5 Task Design v1.1.pdf][10]
 
Using the data and the tasks from FR1-FR3, this tests whether direct electrical brain stimulation during poor memory states improves memory retrieval. 
*Objective:* To determine if closed-loop stimulation enhances recall compared to no stimulation.
    ** note: cat5/FR5 experiments were designed for closed loop stimulation. However during data collection a technical error was discovered in which a subset of participants had classifiers trained on permuted feature labels. This led to those participants having classifiers that triggered stimulation that was random with respect to memory encoding state; i.e. effectively open-loop. **

# 2. Lab-Developed Experiments

## Memory Mapping (MemMap)
 [Memory Mapping Experiment.pdf][11]
 
In this experiment, participants were presented with (non-semantically associated) pairs of words. They were then required to complete: 1. cued-recall phase, 2. Recognition (old/new) phase. 50 Hz Stimulation is launched to multiple locationg across the hippocampal anterior-posterior axis, within-subjects (with one stimulated site per session). Stimulateion is launched during one of three conditions: 1. encoding, 2. retrieval (both cued recall and recgntion), 3. No-stimulation. This design was orriginally used as a provocation test for the prediction of verbal memory decline after hippocampectomy in epilepsy patients. 
*Objective:* To map memory eloquent regions in the hippocampus for prediction of memory decline following resective neurosurgery. 

## Externalized Free Recall Courier (EFRCourier)
 [EFRCourier][12]
 
Similr to the Courier task, except patients are encouraged to vocalize their responses even if they are uncertain if the word they are saying is correct or not. 
This hybrid verbal-spatial task investigate the effects of theta-burst stimulation on memory. It will also test for differences between 3 and 8 Hz stimulation on verbal and spatial memory measures. 
*Objective:* To determine how theta-burst stimulation can affect memory recall across modalities.


  [1]: https://osf.io/q5vnp
  [2]: https://osf.io/py8ek
  [3]: https://osf.io/t3ruv
  [4]: https://osf.io/nv4dw
  [5]: https://osf.io/fxk9a
  [6]: https://osf.io/g2pvn
  [7]: https://osf.io/7aqh3
  [8]: https://osf.io/grkhp
  [9]: https://osf.io/z8yef
  [10]: https://osf.io/vwnt9
  [11]: https://osf.io/zm28y
  [12]: https://osf.io/a3wyx