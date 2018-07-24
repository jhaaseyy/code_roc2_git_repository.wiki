# Strateole2 Todo list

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