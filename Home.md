# Heartbeat-Counting-Task Wiki

# Table of Contents:
- [Hardware](#Hardware)
- [Installation](#Installation)
- [DLL File](#DLL-File)
- [LabJack](#LabJack)
- [Running the task](#Running-the-task)
- [Data Location](#Data-Location)
- [Help](#Help)

## Hardware
* Windows OS - required

## Installation
1. Install [PsychoPy3](https://www.psychopy.org/download.html)
2. Download [repo](https://github.com/laureate-institute-for-brain-research/Heartbeat-Counting-Task/archive/refs/heads/main.zip)
   or clone repo by:

   `$ git clone https://github.com/laureate-institute-for-brain-research/Heartbeat-Counting-Task.git`

## DLL File
This tasks uses parallel port to send event codes to an an acquisition device like BIOPAC.
However, the package needs to verify the location of where this DLL file is located.

*If you don't have a parallel port, ignore this step*
1. Enable parallel port by editing the **study-ONLYHC.params** file and edit the signal_parallel line to this: `signal_parallel True` 
1. Locate the path of the downloaded repo e.g. `C:\Users\username\Downloads\Heartbeat-Counting-Task-main`
2. Edit line 52 in the **StimToolLib.py** file so that the location points to the *inputx64.dll* file

   Example: Line 52 would be:
```
parallel_writer = ctypes.windll.LoadLibrary('C:\Users\username\Downloads\Heartbeat-Counting-Task-main\inpoutx64.dll')
```
**Be sure to edit the path to YOUR correct path location**

## LabJack
An alternative to using a parallel port is to use the [labjack products](https://labjack.com/products)

If you are using a labjack, be sure to install the (python ljm library)[https://labjack.com/support/software/examples/ljm/python]
And in your session .PARAMS file, be sure to have these values:

```
signal_parallel True
parallel_port_address labjackT4
```

Before running the task, it is best to run the psychopy script *ljtest.py*.
This script, simply sets the pin DIO4-11 to 5 volts.

Be sure you have some sort of method to test the voltage of these pins.

To setup the wiring. refer to this (page)[https://jinhyuncheong.com/jekyll/update/2016/06/16/LabJack.html]
**Just be sure that labjack's DIO4-11 aligns with the biopac digital I/O 0-7


## Running the task
1. Open Psychopy3 Runner View
2. Click the green '+' button to add the **StimTool.py** file.
3. Highlight the **StimTool.py** file and click the Green Running man button to run the script.
4. The StimTool Dialogue will open and enter:
   - Subject ID. Can be any string e.g. TEST
   - Administrator ID. Can be any string e.g JT
   - Experiment Order - *study-ONLYHC.TL*

## Data Location
Default data location will be in the `C:\TaskData\` folder.
You may also change this location by setting the **output_dir** configuration in each of the corresponding study-ONLYHC.PARAMS file.

## Help
If you still need additional help. Submit an issue ticket or email me at [jtouthang@libr.net](jtouthang@libr.net)

