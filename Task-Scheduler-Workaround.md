When Aerial is started by Windows as a screensaver it often will studder, slow down, and use more computing power than it should, or does use when launching it from the command line or using the preview button. As far as we can tell, this is not a problem with Aerial, but a problem with Windows.
Obviously this is huge problem, you don’t want your glorious screensaver to studder and look bad. The best way we have found to work around this problem is to use Window’s built in Task Scheduler to run Aerial. In most cases this should increase performance and prevent most frame stuttering.
### How to set up Aerial to run via Task Scheduler
1.	Download the latest version of Aerial from the releases page if you haven’t already. Once Aerial is downloaded, follow the install instructions but do not install the .scr file. Instead, rename aerial.scr to aerial.exe

2.	First you need to disable any screensavers your currently have set up. Have two screensavers try to run at the same time isn’t going to work. Do this by opening your screen saver settings and choosing the “(None)” option.

![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/SSnone.png)

3.	Open Task Schedular. You can do this by pressing the windows start flag key and searching for “task scheduler”. Once Task Scheduler is open it should look similar to this:
![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/TSinit.png)

4.	Click the “Create Task” button. A window that looks like this should open. Name the task “Aerial”, “Screensaver”, or something similar.
![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/TScreate_window.png)

5.	Click on the “Triggers” tab and then the “New…” button. Click the top of the dropdown and select “On idle”. Click “OK”.
![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/TSnew_trigger.png)

6.	Click over to the “Actions” tab and then click the “New…” button. Use the “browse” button to find the location of the renamed aerial.exe file. Add a “/s” to the arguments box. Click “OK”.
![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/TSnew_action.png)

7.	Click on the “Conditions” tab. Check the box that says “Start the task only if the computer is idle for:” and set the dropdown next to it to however long you want your computer to wait to show Aerial. Uncheck the box that says “stop if the computer ceases to be idle” and set the “Wait for idle for” to “Do not wait”. Also uncheck the box that says "only run if the computer is connected to AC power." Click “OK” to finish setting up the task.

![](https://raw.githubusercontent.com/OrangeJedi/Aerial/master/images/task_scheduler/TSconditions.png)

8.	You should see your task in the list on the main Task Scheduler page. Aerial will now start as configured and should run better than when installed as a screensaver
