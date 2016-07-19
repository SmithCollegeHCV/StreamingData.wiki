##19/07
- start the third condition

***
##18/07
- condition 2 merged!

***
##07/07 - 15/07
- brush added
- changed the way how information of the three lines is stored, to be more specific, the old way in which we used ".datum" is not giving us a constant array, it is just a reference that is being updated. So I made the copy of the three lines into an object and make the "noise" and "value" into their features. 
- successfully get data of the selected zone
- made the general.js and conditionComponents.js workable for both the conditions
- submit button works well
- made a new css file for condition 2 

***
##06/07
- created a function to return the index of the brushed zone and associated it with the brush element
- trying to apply function "checkForAnomaly" to the brushed zone instead of the whole display zone

***
##week7 27/06 - 01/07
- start working on the second condition
- make a copy of the three lines and display them next to the original lines every time the user click the button, no lagging problem this time!
-modified the layout of the webpage

***
##week5 - week6 13/06 - 24/06
- instead of reading the whole dataset and moving the whole line, we created a temporary array that only holds the data which is on display, and use the "push" and "shift" to update the array. Lagging problem solved!
- added border to the display zone, make the border shrink every time the user click the button, just to show them they successfully clicked the button.
- generated enough dataset (nine in total, three for slow, three for medium, three for fast)

***
##10/06
goal for today: finish the tutorial!

***
##09/06
goal for today: finish the first page for the tutorial, which displays a simple version of a line with out anomaly and make it loop.


end of the day:
finished the first page, and generated some datasets for the tutorial.
***
##08/06
- Sam helped me set up the node and redis so I can view the webpage on my own computer
- start making the tutorial which is displayed before the survey starts
***
##07/06
- added eventListener to spacebar, enter key and click
***
## 06/06
- still trying to figure out the lagging problem while using another way to draw the line(read three datasets and store them in an array before drawing line), but end up deciding to move on to the next stage first.
***
##week3 31/05 - 03/06

day5: figure out what causes the line to lag, add more interactions to the visualization.

day4: Same goal as yesterday's, change plan!

- just keep making copies of the first svg and add it to the second one.

end of the day: successfully add the eventListener to "enter" key, but the visualization start to lag.

day3: Make another svg on the left half of the window after the user click the key, which  shows the current portion of the path. My current plan is:

- make an identical svg as the first one.

- make the path move without showing its movement, show a capture of the svg when the user click it.

 end of the day: Made a svg but can't capture a series of movement of the line(I can capture one), which means...the plan didn't work :(

 day2: Add eventListener to a key, so that the user can click the key after detecting an abnormal pattern(stretching, shrinking or anomaly), after clicking the key, get a screenshot of the svg and display on the right half of the window.

 end of the day: successfully add the eventListener, but Jordan gave a better solution for the display part. Instead of getting a screenshot, I can create another svg file so it is easier to keep track of the data and make interaction with the data.

 day1: try to figure out how to "stretch" the data using java, my current plan is
- get a list of random number and make stretching on these data

- instead of taking there index as their x coordinates, multiply their index by 2 or 3, and also the index of the following 10 numbers(all the parameters can be changed if not appropriate)

- calculate the total offset of the index and add the offset to every following data

- read the tsv file and try to modify the file and add noise and anomalies in it

 end of the day: Instead of rewriting it again and add the anomaly, I add the anomaly directly while writing the file, which also works. 
***
##week2 23/05 - 27/05

-   Using java to generate a tsv dataset with specific pattern and a certain amount of noise and anomalies
-   Using d3 to read the tsv file and draw the corresponding lines on the browser(visualize data) 
***
##week1 16/05 - 20/05

-   Learn how to use d3 and create simple shapes using d3
***