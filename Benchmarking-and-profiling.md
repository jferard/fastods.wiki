# Benchmark
## SimpleODS installation
To benchmark FastODS, you'll have to install the SimpleODS jar, which is present in the ```src/bench/resources``` folder. Assuming that you have just "git cloned" the repo and that you are in the fastods directory, just type the following line in your command-line interface:
```
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=src/bench/resources/simpleODS-0.5.3.jar
```
## Run the benchmark
Then run the benchmark:
```
mvn -P bench -Dtest=Benchmark test
```

## Results of the benchmark
On my (very slow laptop), the results for the [commit number](commit) are:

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