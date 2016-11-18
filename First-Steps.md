### To use WorkoutEditor the first time, you have to do some steps<br>
1. Download .zip file and unpack it to a folder of your choice<br>
<br>
2. Create a new Environment Variable QT_QPA_PLATFORM_PLUGIN_PATH with value <Path of WorkoutEditor>\platforms<br>
Example: C:\Program Files\WorkoutEditor\platforms<br>
<br>
3. If you want to use WorkoutEditor with Dropbox or GoogleDrive, create a folder (e.g. WorkoutEditor) in the cloud folder and copy the **WorkoutEditor_values.ini** in this folder.<br> 
<br>
4. Start WorkoutEditor and you will get a MessagesBox "No User Information"<br>
Please press ok and open Preferences (Menu->Options->Preferences) and fill the following entries<br>
**Athlete Folder:** Insert your Name with a /. This entry represent the Athlete Folder of you in GC<br>
Example: /Thomas<br>
**Athlete YoB:** Insert your Year of Birth. It is necessary to calculate Run and Swim total work / KCalories<br>
**Workout-Schedule:** Insert where the Schedule files should be stored. Please insert the complete Path. For cloud user, use the folder your created at step 3.<br>
Example: C:/Dropbox/WorkoutEditor<br>
**Standard-Workouts:** Insert where the Standard Workout files should be stored. Please insert the complete Path. . For cloud user, use the folder your created at step 3.<br>
Example: C:/Dropbox/WorkoutEditor<br>Restart WorkoutEditor after this step. Now you will have an empty Week and Year Calender you can fill.<br> 
<br>
5. WorkoutEditor use some information out of user defined fields from GC. I use e.g **Workout Code** (Short Text) and **Workout Content** (Text) to store WorkoutCode and the average of Intervall / common workout information to GC. You have to define user fields in GC(if not already done) and add these fields in Preferences. Go to Selections Tab, select JsonFile and add the Name of the fields.<br>
<br>
6. Set up your Threshold values at Preferences<br>
<br>
7. You can use the predefined values in Selections for Sport, Level, Phase, Cycle, WorkoutCode and IntEdtior but you can delete them and create your own but don´t delete Athlete,Device and Sport at JsonFile!



