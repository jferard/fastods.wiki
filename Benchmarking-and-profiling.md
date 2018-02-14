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
* FastODS version: 0.5.1
* SimpleODS version: 0.5.3
* JOpenDocument version: 1.3

### On Ubuntu 17.10, 15,6 Gio, Intel® Core™ i5-6600K CPU @ 3.50GHz × 4
#### Filling a 5000 rows, 20 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 77 | 58 | 240
SimpleODS | 178 | 162 | 268
JOpenDocument | 627 | 514 | 1367
SimpleODF | 63126 | 62821 | 64731

#### Filling a 10000 rows, 40 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 222 | 220 | 228
SimpleODS | 832 | 782 | 947
JOpenDocument | 2129 | 2105 | 2219
SimpleODF | not tested (too slow) ||

#### Filling a 15000 rows, 60 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 494 | 491 | 499
SimpleODS | 1999 | 1899 | 2199
JOpenDocument | 5278 | 4940 | 5832
SimpleODF | not tested (too slow) ||

### On Windows 10, AMD E1-2500 APU, 4 Go
TODO
### Filling a 5000 rows, 20 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------

### Filling a 10000 rows, 40 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------

### Filling a 15000 rows, 60 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------

You can see that FastODS is around ten times faster than JOpenDocument. SimpleODF is clearly not the right tool to write large ODS files.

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
