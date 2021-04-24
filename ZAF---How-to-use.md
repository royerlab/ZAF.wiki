## How to use?

### Start GUI
After changing the ZAF clone directory in your terminal, you can start GUI with:

```bash
python3 -m python.gui.gui
```

### GUI

Using ZAF+ is very simple. There are only three types of tabs in this program: **Dashboard**, **Log** and **Program**. <br/>
Dashboard displays the overview of the entire program. 

![zaf_dashboard_ss](https://user-images.githubusercontent.com/15677695/115940286-c4735400-a455-11eb-921e-84406734edd1.png)

On the left half, **Control Panel**, there are two buttons, **Add program** and **Exit ZAF**.<br/>
You can add a new feeding/cleaning program by pressing **Add program**.<br/>
To exit ZAF+, press **Exit ZAF**.

On the right half, **Programs**, you can instantly activate or deactivate each program by checking or unchecking the boxes.

The **Log** tab displays all program logs. You can find the record of how and when your programs were executed. You can also find if any error has occurred.

![zaf_log_ss](https://user-images.githubusercontent.com/15677695/115940289-c5a48100-a455-11eb-8591-65a4b8904c33.png)

The **Program** tab is where you set all the detailed conditions for feeding and washing.

![zaf_program_ss](https://user-images.githubusercontent.com/15677695/115940290-c63d1780-a455-11eb-9315-777314ef3fd1.png)

On the upper left, there are four execute buttons.<br/>
**Run**: Run the program.<br/>
**Reset**: Reset the program to the default state.<br/>
**Duplicate**: Duplicate the current program.<br/>
**Delete**: Delete the current program.<br/>

In **Program Type**, you can select two types of program.
* Feeding and washing: Feeding followed by washing<br/>
* Only washing: Only washing but no feeding<br/>

In **Select day of week**, you can select the days of week to run the current program.

In **Select time**, you can set the time to run the current program.

In **Food Quantity** on the right side, you can set which tank to feed/wash by checking the boxes and select the amount of food to feed by selecting one of the number from 1 to 4. The higher the number the more food.

### Persistent Feeding and Washing Programs

ZAF+ GUI saves a small JSON file for each created program and sets the corresponding crontab task to be able to run all the programs no matter GUI is running or not at the scheduled time.

Saved JSON files can be found in the `prod/zaf_data` folder.

