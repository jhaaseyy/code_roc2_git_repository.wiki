# Strateole2 Todo list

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