# Strateole2 Todo list

Big Picture
September 4 2018 - Jen to LMD, Paris, to re-integrate ROC2
* ROC2.2, and ROC2.1 start up with saved reliable boot sequence
* ROC2.3 as backup (because of requirements for Inter Process Communication)
* Final Hardware Documentation
* - cad/altium design diagrams in folders in Dropbox sufficient to build another unit
* - hardware tracking document
* - operations manual
* - Documented Operations manual and hardware description (cables!!, antennas!!) for LMD to integrate/run equipment.

2018-08-06
* Get a cable that works (Jimmy, John)
* Jimmy run ROC2.1 and see if cable fixes the communications problems
* Run the whole verification list on ROC2.1
* Verify for 2.1 that with default configuration, when we power up and power off it always starts with correct config.
* Retest Low Power mode (still not possible for it to turn off and turn on?)
* minimum requirement: if it goes to low power and doesn't come up, we need to be able to cycle power and have it come up working. 
* (beware problems where the mode is set to low power and when it comes up, it is told to go into the same mode, and it gets stuck in low power)

2018-07-25
 Steven - 
* Check in ROC2.3 software - make sure it still works after getting it back from Dave (whole verification list)
* TC command
* Boot sequence
* Data that doesn't get sent from standby mode.
* documentation for procedure to verify the gps.conf, zephyr.conf, and roc.conf are updated and set to the desired ones.
* write install procedure and load configuration procedure in Operations Manual (draft)
* 0-5 on attached scan of flowchart from 2018-07-30
* Maintain a list of features/bugs to be added to software
* Modify GitHub readme to include the procedure for choosing the branch, provide instructions for how to do this here.
* RocInit and TC functions - add to ppt flowchart and get answers from Dave
* practice commenting these first in GitHub branch
* Need an obvious version tracking from zephyr.h and roc2.h to appear on GitHub
* send a TC to replace the gps.conf file, including a save config to boot to provide a way to change the gps configuration without doing interprocess communication.
*
* create doxygen template for Jennifer to write software requirements into a *.c code file 
* * (based on code_standards/matlab_example)
* * minimize spurious output from doxygen
* Big Picture: Capability of writing our own software modifications
* Software documentation
* operations manual

Jimmy -
* Use Altium to look at some files in roc2_interface_rev03
* Help with physical lab setup
* connector diagram and answers from Dave
* compile the information from Dropbox and make this the first altium project.
* Install software and create archive of current status of Roc2.1
* * GPS serial numbers
* * install altium on kaibab vmware 
* test ethernet connections on ROC2.3
* CAD drawing of antenna installation on roof



2018-07-24
* Steven - Need an obvious version tracking from zephyr.h and roc2.h to appear on GitHub
* put instructions for git commit etc on readme.md
* create archive of current status of Roc2.3
* create doxygen template for Jennifer to write software requirements into a *.c code file 
* (based on code_standards/matlab_example)
* minimize spurious output from doxygen

Jimmy - 
* Install software and create archive of current status of Roc2.1
* GPS serial numbers
* install altium on laptop and kaibab vmware 1pm Wed

2018-07-20
(not in order or priority, to be organized later)
* Jimmy - test ethernet connections on ROC2.3
* Steven - send a TC to replace the gps.conf file, including a save config to boot to provide a way to change the gps configuration without doing interprocess communication.

* Software capabilities:
* put instrument mode into housekeeping data
* put actual diagnostic output into roc_log.txt and zephyr_log.txt, especially version number.
* remove the diagnostic output line for power toggle check that Nance put in when running zephyr -v
* (currently 5 times/sec it sets or checks the voltage on the power toggle  pin - is this what we want?)

See Strawsondesign as an example:
https://github.com/StrawsonDesign