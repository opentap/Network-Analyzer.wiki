# Add New Traces
In each measurement setup process, we can add multiple traces based on what measurements you want to retrieve from your instrument. Here we will use Standard Measurements([How to setup](https://github.com/opentap/Network-Analyzer/wiki/Standard)) as an example.

After you add Standard Measurement Channel Step, there will be one child step called Standard New Trace. Select this step, then you can choose the measurement in the dropdown menu, and click "Add New Trace" button.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/a115800f-953b-4b62-a491-8b5b1e58ca06)
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/44556fd7-f17e-484d-8ab4-c32c768b6d8d)
Then you will have the new trace as a child step under "Standard New Trace" step. For default, we have s11, and now we will have both s11 and s22 here.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/dba26c14-389b-4169-ab41-f0c47a5e355a)

# Configure Traces
You can change the settings of the trace you select in the editor. Here, we will select S11 trace for an example.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/1b001bfa-dc42-4e88-9157-33703afa3771)
Here, trace name, measurement, window and sheet are all configurable.
## Child steps of trace configuration.
### Trace Format
Click Trace Format button, you will have a child step of current trace, where you can configure all trace formats.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/fd7a428a-837b-47ab-bf3d-1f48ea0505c9)
### Trace Title
Click Trace Title button, you will have a child step to setup your trace title displayed in your network analyzer.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/e1167c46-bab2-4ea6-8a0b-86841dc38699)
### Markers
You have have as many as markers you want to display on your instrument. Click Marker button, you will have a child step for each marker you added.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/0980bc13-f22a-47bb-ac39-0de7aa1de9b7)
You need to setup the x value of the markers
### Trace Limits
Trace Limits are important configurations. Click Trace Limits button, the child step contains everything you have in your network analyzer. You can setup everything here.
![image](https://github.com/opentap/Network-Analyzer/assets/90785338/88ae0e5f-1a55-48a2-b630-912e5743a05e)

# Results
After running the test steps, this is the result screenshot from Network Analyzer.
