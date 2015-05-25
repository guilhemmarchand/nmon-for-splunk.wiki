1. INTRODUCTION

NMON is short for Nigel's Performance Monitor and is available on AIX Systems, Solaris (with Sarmon), Linux and now ARM Systems. 
This is a great all in one Performance Monitor tool which provides a very large amount of system performance informations and can be used in different scenarios. 

The classical way to use NMON, running the "nmon" command in terminal, opens a Real time monitoring interface, giving you access to many system informations within a single screen: 

Beyond this terminal interface, NMON is very often used as a Capacity Planning and Performance tool by running NMON in csv generating mode all along it's run time, for later cold Analyse.

There is very few (or none) solutions to Analyse these data with a global and historical vision (Excel has its limits), fortunately Splunk's power is here and this Application will, i hope, answer to your needs.

Here are some useful links about NMON:

http://nmon.sourceforge.net/pmwiki.php

http://www.ibm.com/developerworks/aix/library/au-analyze_aix

Analysing NMON csv data is not easy because of a very specific format Splunk cannot directly manage. (One big problem stands in the event timestamp identification which is very uncommon and defined by a non timestamp pattern)
This is why i decided to develop this App, based on my own professional experience in Unix systems Capacity Planning, to provide to anyone interested a powerful too to Analyse NMON data with an Enterprise Class Application.
In a few words, here is how the App works:

After installation, the App is ready to be used, out of the Box
Default installation has a file monitor that watches for any new nmon file located in "/opt/splunk/etc/apps/nmon/var/nmon_repository"
When a new file is found by Splunk Archive Processor (such as any monitored file or directory), Splunk will call a third party Python (or alternative Perl) script
Converter scripts "nmon2csv.py / nmon2csv.pl" will translate nmon data into several csv files in "/opt/splunk/etc/apps/nmon/var/csv_repository"
By default, Splunk will watch for this this directory running in "batch" mode, meaning any csv file within this directory will be indexed then deleted (you should not need to keep these files)
Once indexed, NMON Data will be ready to be analysed within any available views
