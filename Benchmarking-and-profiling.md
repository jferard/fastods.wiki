# Benchmark
## SimpleODS installation
To benchmark FastODS, you'll have to install the SimpleODS jar, which is present in the ```src/bench/resources``` folder. Assuming that you have just "git cloned" the repo and that you are in the fastods directory, just type the following line in your command-line interface:
```
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=src/misc/bench/resources/simpleods-0.5.3.jar
```
## Run the benchmark
Then run the benchmark:
```
mvn -P bench test
```

## Results of the benchmark
* FastODS version: 0.5.0
* SimpleODS version: 0.5.3
* JOpenDocument version: 1.3

### On Ubuntu 17.10, 15,6 Gio, Intel® Core™ i5-6600K CPU @ 3.50GHz × 4
#### Filling a 5000 rows, 20 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 148 | 104 | 411
SimpleODS | 199 | 158 | 334
JOpenDocument | 529 | 441 | 1182
SimpleODF | 64664 | 64363 | 66152

#### Filling a 10000 rows, 40 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 451 | 421 | 536
SimpleODS | 846 | 800 | 891
JOpenDocument | 1851 | 1815 | 1912
SimpleODF | not tested (too slow) ||

#### Filling a 15000 rows, 60 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 1275 | 1075 | 1949
SimpleODS | 2010 | 1941 | 2124
JOpenDocument | 4567 | 4339 | 4975
SimpleODF | not tested (too slow) ||

### On Windows 10, AMD E1-2500 APU, 4 Go

### Filling a 5000 rows, 20 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 1637 | 731 | 5787
SimpleODS | 1280 | 1095 | 2414
JOpenDocument | 5765 | 3825 | 20688

### Filling a 10000 rows, 40 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 5512 | 4197 | 9374
SimpleODS | 7395 | 6435 | 8101
JOpenDocument | 20860 | 18633 | 25513

### Filling a 15000 rows, 60 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 12489 | 10403 | 15211
SimpleODS | 20457 | 19691 | 21650
JOpenDocument | 45536 | 40081 | 58593

You can see that FastODS is 3 to 4 times faster than JOpenDocument. SimpleODF is clearly not the right tool to write large ODS files.

# Profiling with VisualVM
## Download and install VisualVM:
* Windows: https://visualvm.github.io/download.html.
* Ubuntu/Debian:

    sudo apt install visualvm

Install and configure the Startup Profiler plugin: https://visualvm.github.io/startupprofiler.html.

## Step 1: Preset
Create a profiling preset named "fastods" (Preset Name):
* Start profiling from classes: `org.apache.maven.surefire.booter.ForkedBooter`
* Do not profile packages: `java.*`, `javax.*`, `sun.*`, `sunw.*`, `com.sun.*`

## Step 2: Launch VisualVM
Click on the clock icon (Profile startup), and set application configuration, select "fastods" preset for settings, and copy arguments to clipboard.

## Step3: Start the profiling
Type the command:

    mvn -P profile -Dtest=ProfileFastODS#testFast test -DfailIfNoTests=false -Dmaven.surefire.debug="<copy from clipboard and escape quotes>"

Example:

    mvn -P profile -Dtest=ProfileFastODS#testFast test -DfailIfNoTests=false -Dmaven.surefire.debug="-agentpath:/usr/share/visualvm/profiler/lib/deployed/jdk16/linux-amd64/libprofilerinterface.so=/usr/share/visualvm/profiler/lib,5140"

### Note
If you see a warning: "Profiled application started too soon", just wait for the command line message "Waiting for connection on port 5140". Type a CTRL+C, then click cancel in VisualVM window.

Currently, the most greedy methods are:
* ```XMLUtil.appendEAttribute```: 30% of the time, 9.6 million calls
* ```FullList.init```, ```set```, ```get```: 27% of the time
* ```HeavyTableRow.appendXMLToTableRow```: 11% of the time, 3.2 million calls
