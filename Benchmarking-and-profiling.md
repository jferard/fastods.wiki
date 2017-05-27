# Benchmark
## SimpleODS installation
To benchmark FastODS, you'll have to install the SimpleODS jar, which is present in the ```src/bench/resources``` folder. Assuming that you have just "git cloned" the repo and that you are in the fastods directory, just type the following line in your command-line interface:
```
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=src/misc/bench/resources/simpleods-0.5.3.jar
```
## Run the benchmark
Then run the benchmark:
```
mvn -P bench -Dtest=Benchmark test
```

## Results of the benchmark
On my (very slow laptop), the results for the [commit number](commit) are (without warmup and in ms):

### Filling a 5000 rows, 20 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 339 | 285 | 463
SimpleODS | 1417 | 1146 | 1941
JOpenDocument | 2489 | 2330 | 2685

### Filling a 10000 rows, 40 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 1394 | 1221 | 1585
SimpleODS | 8588 | 6562 | 11935
JOpenDocument | 17082 | 14085 | 20085

### Filling a 15000 rows, 60 columns spreadsheet
name | average time | best time | worst time
-----|--------------|-----------|-----------
FastODS | 3053 | 2645 | 3536
SimpleODS | 21356 | 18884 | 25359
JOpenDocument | 42963 | 25839 | 57028

You can see that FastODS, unlike SimpleODS and JOpenDocument, takes roughly a linear time (depending on the number of cells) to create spreadsheets: 339 * 4 = 1356 ~ 1394 and 339 * 9 = 3051 ~ 3053.

# Profiling with VisualVM
Download and install VisualVM: https://visualvm.github.io/download.html.

Install and configure the Startup Profiler plugin: https://visualvm.java.net/startupprofiler.html.

## Step 1: Preset
Create a profiling preset named "fastods" (Preset Name):
* Do not profile packages: java.*, javax.*, sun.*, sunw.*, com.sun.*
* Start profiling from classes: org.apache.maven.surefire.booter.ForkedBooter

## Step 2: Launch VisualVM
Click on the clock icon (Profile startup), and set application configuration, select "fastods" preset for settings, and copy arguments to clipboard.

## Step3: Start the test
Type the command:
```mvn -P other -Dmaven.surefire.debug="<copy from clipboard and escape quotes>" -Dtest=ProfileFastODS#testFast test```

Note : if you see a warning: "Profiled application started too soon", just wait for the command line message "Waiting for connection on port 5140". Type a CTRL+C, then click cancel in VisualVM window.

Currently, the most greedy methods are:
* ```XMLUtil.appendEAttribute```: 30% of the time, 9.6 million calls
* ```FullList.init```, ```set```, ```get```: 27% of the time
* ```HeavyTableRow.appendXMLToTableRow```: 11% of the time, 3.2 million calls
