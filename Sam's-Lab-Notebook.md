## Friday Aug 12th 


## Thursday Aug 11th
I continued to try to run unit tests this time with mocha as the test runner and then benv to mock the html page but it continued to fail. I am not sure how to run unit tests with d3 or how to mock the webpage so that I can test the components. It is vital to have unit tests because then you can do cross browser tests and it is frustrating that I cannot figure out how to do it.  After trying to do the browser tests, we went back to the cmp to take more photos and then I tried to run the model but it took a long time so I gave the photos to Jordan. It will take a long time!   

## Wednesday Aug 10th
Using JSDOM with tape worked but then I was having trouble loading in d3 to test components. Most of the time the test failed. We met up to talk about the website and tried to create a model at the digital media center but the 3d modeling options were not that great and we decided to use the previous method of modelling with several different photos to create a model. We went to the cmp to start taking pictures.

## Tuesday Aug 9th 
Finished the home page and sent it to Jordan. I then worked on trying to create unit tests for the experiment. I first tried to use tape with tape-run to do the unit tests but I found that I cannot test any of the experiments because I have to check things that use d3. I cannot mock a webpage, so I had to use JSDOM to try to mock the webpage. 

## Monday Aug 8th
Worked on adding some finishing touches like buttons to navigate between pages. I then created views for all the pages and tried to mimic what a user's interaction might look like. I sent those to Jordan and then started working the home page. The home page went a lot faster because I already had all the content that I could need for it. Creating a photoshop template of a website takes a surprisingly large amount of time mostly because you have to find all the individual style elements and format them. 

## Friday Aug 5 

I continued working on the template of the website. I tried to think of all the possible use cases and added a nav bar and the potential sections that would be included. I created a color pallet of the fashion plate and worked. I set several frames for each section and generally continued to work on the layout of the page. 

## Thursday Aug 4
I spent the day working on the website layout at the cmp. I finished the background and the general layout of the website but still will be working it on it on Friday. 

## Wednesday Aug 3
There was a couple things wrong with the tutorials so I fixed the spacing and the error directions which were incorrect. I then started documenting the tutorial code and added any new functions that were added into the general and create component files. I texted everything and then moved the changes onto the server so Jordan can launch the newest sets of experiments.I then started working on the website template for the hat project. I grabbed a color palette from the image that Jordan sent me and then I also grabbed backgrounds and vector graphics to make the website aesthetically pleasing. I also searched for hat images and images to populate the website and finally I also looked for fonts.  

## Tuesday Aug 2 
 I worked some more on tweaking the experiment codes. I added warnings when the user incorrectly tries to submit codes. I got to experiment with transitions which was interesting. These changes took longer than I expected I also finished the tutorials for d2 and d3. 


## Monday Aug 1
I figured out how to add the codes and chapters on Monday. I cleaned up the python file and sent the results to artemis. I then started working on adding interaction to the d3 experiment. I added toggle buttons so you can choose multiple conditions in d3 and I removed tick marks from the experiments.I added brush max size limits. 

## Sunday Aug 2
Continued to  work on the mental health project for a couple of hours. Mostly trying to get the information into the right format. 

## Friday July 27

Worked on the mental health project. I was trying  to combine two files that created a tree. I had to figure out what values to encode and what to get rid of. I couldn't figure out how to add the chapter codes. I investigated the tree structure primarily because I was unfamiliar with the trees and also looked at tutorials to figure out how to add the Codes. 

## Thursday July 28
I was double checking the tutorial pages and merged into master and sent the results to jordan. I then started working on the mental health project. I got both example programs running and I emailed Ji Won to see what each node should contain. I was mostly exploring the project and trying to make sense of the code before I started developing. Jordan got back to me and we changed out the interaction with screenshots as it might effect the results. That was a quick fix and I merged with master. Still waiting for tutorial 3 feedback but I think it will not take that much time to change that either because the structure of the tutorial is already set up. 

## Tuesday July 26 && Wed July 27
I started working on the final condition which was easy because all I had to do is add a couple more buttons to tutorial 2  and check that the information sent to the backend. I merged with master and then began working on both tutorial 2 and 3. The tutorial page was difficult to read because there were lots of different switch statements so I broke it into smaller functions, making it easier to read and debug. I wanted to add user interaction but the general and component files were not rendering correctly. I just copied and pasted from those js files at the end of the day. I also added logic to switch the tutorial based on tutorial div on the html. I added a boundary function to make sure that it is stops at the first and last page and also added conditionals based on step so that it calls the intro, exit, and tutorial functions correctly. It also took a long time to correctly format the page with the interaction. I finished tutorials 2 and 3 for the most part

## Monday July 25 
Merged and tested the logs on master. Everything works well. I then returned to the closed captioning project. I found out how to concat and iterate through the audio segments but it is giving me pretty bad results. I have to spice in segements of 10-15 seconds. I realized I have to concat the object results which doesn't work simply with object.update(new_object). I will have to figure out how to concat this complicated objects before I can get it to work. 

## Friday July 22
Continued to work on the anomaly codes to make sure that all the conditions in each difficulty works and sends to the back end correctly. I also continued to work on the Mental Health project. 

## Thursday July 21
Today I launched d1 spd 2 and merged in the changes made in the previous days (changing the data anomalies to fit into spd 0), I spent most of the day working on adding anomaly codes into all the data and making sure that it is logged into a time sheet and also is sent to the backend. Now instead of a T/F if anomaly exists it send you an anomaly list if they exist. I also spent more time on the Mental Health project. I got the code running and started looking at the different libraries that the team was looking at. 

## Wednesday July 20
I looked at the issue with the closed captioning. The lengths of the videos are too long to hit the api all at once so I had to chunk the video segments. I was trying to use one library that was not working so I switched to pydubs. I also worked on creating a speed  0 instead of a speed 3 because the speed was too high. I then checked the data but the data for speed 3 does not work for speed 0. I then noticed that the speed of the data also depends on the computer used. We decided to use codes to label Anomalies. I also created a text files of times of when the anomalies occur for each condition. I also started working on the Mental Health project, I mostly tried to figure out what the problem was and how to setup the project. 

## Tuesday July 19
I created documentation for the project in the read me including basic commands to run the project. I then redid the css files because the merge effected the layout of the pages. I then was working on fixing the closed captioning program. It was not getting the best results and even when it did get a result that made sense it would miss words. I added a grammar program to fix capitalization and also find missing words like a, the, I, etc. I ran it with one of the videos but because of the length of the videos, the APIs will not except the audio. I have to chunk the audio and send it in parcels. I also, went into the server pulled down the latest batch and uploaded the changes to master. I tested both the front end interaction and also looked at the Data to check if it saved. 

## Monday July 18
Alice finished condition 2 so we began merging the master and her branch. I had changed the loading in the branch a while ago so we had to figure out how to merge her code with browserify. There were many merge conflicts so it took a long time to merge but it works! 

## Friday July 15
I fixed the data issue again today and triple checked that it would work. Pushed to master and pulled into the server. Today I was working on choosing the best word. It is mostly working but there is a bug in it that I cannot really find. There was an issue with None types that I solved but it is very close to creating the correct sentence. 

## Thursday July 14
I was working on creating a parser that would create a list of dictionaries with the same word and its probabilities so I can quickly sum and choose the best word. Found out that the data in the streaming data project wasnt being saved correctly again. 

## Wednesday July 13
Today I was working on comparing different api's and their probabilities to create the best subtitle answer. I have decided to use weighted average. Mostly I was hanging out with the other lab and giving tours and eating amazing indian food. 

## Tuesday July 12 
Focused on the closed caption project. I wrote a python method to parse the api response into an srt and automatically load captions into the video file. 

## Monday July 11
I spent most of the day looking up how to run unit tests. I downloaded testling and tape to run unit tests but whatever I tried to do it wouldn't work. I continuously failed all my tests. Not sure how to continue but it would be a helpful tool for merging and double checking that everything is running.  

## Saturday July 9th
Looked at different unit test options and read up on them. Started looking at Jasmine with grunt and karma but I think the best option is Tape. I have downloaded it and I am about to start writing tests. 

## Friday July 8th
We launched a batch but all the data was incorrectly saved so I fixed how it was being saved. I also had to fix npm because it was acting weird and it took a while longer than expected. I also started using Watchify to automatically compile all bundle files.  Decided that we really need to start using  Unit tests and have started looking at how we might want to do unit tests considering we are using browserify. 

## Thursday July 7th
I got the transcription software to work for the most part. It converts video to just audio, takes audio hit the apis, and the saves the text. The only problem is I don't have the right times for each  word, so I ended up changing the library I am using to hit the api and ask for the time of each word. My final step is to make and save srt files. 

## Wednesday July 6th 
Today I figured out how to load the documentation properly on to a webpage and you can find it on site:4000/docs. Then I started trying to figure out how to load the variable and the d1 experiment automatically based on a div tag in the html page. It works now and I have merged. I think the last thing you really have to do for d1 is create unit tests but I still havent figured out how to do that. I started working on the transcription software now. Having fun. 

## Tuesday July 5th 
Websockets were messing up on the second batch so I was trying to figure out why they were not working. Jordan decided to switch normal HTTP Posts so I rewrote the code to only use that and pushed to master. I checked the data and it seemed to work! I started to figure out how to document using JSdocs. I documented all the code but couldn't figure out how put them all on a webpage. I also started to look at how to use Jasmine to test our code. Still haven't figured it out. 

## Friday July 1st
I finished the loading problem today and fixed all minor bugs that came with like a button pressed issue and border interaction. Checked that the data was sent back correctly. Merged to master. 


## Thursday June 30th
Today I was trying to figure out what was wrong with the page loading. I tried using synch and defer which comes with HTML5 but that didnt end up working and I was worried that I would have to combine all the files in one big javscript file again. It would work if we loaded it on the main index page but the only problem was that we wouldnt be able to load based on condition. I looked around the web and found browserify which I started to play with.  


## Wednesday June 29
I was working on separating out the graph components and creating a general file which contains the functions that all the conditions would be using. I also spent most of the day trying to figure out why the first batch data didnt look right and why we were getting so many errors. I looked at the pull.sh which worked and it turned out that the pages werent loading sometimes and we were getting a lot of complaints that the experiement wouldnt load. Figured out that some of the pages werent loading in the right order. 

## Tuesday June 28th 

Yesterday I was working on reformatting the code so it is easier to read and much more modular. I also was working on making sure the tutorial works in the way we want it to. I finished the tutorial yesterday and reformatted most of the code. 

## Monday June 27th
Mostly working on fixing the timer issue so that it validates after 5 min and moves to the next page. I then found out that I made a mistake on a merge and didnt include some of Alice's code so we put that code into the d1.js file. Then I was finding that the additional survey questions didnt have a page id so were being saved to the database incorrectly. I fixed that and upon looking at the database found out that the mouse recordings were broken because of how I changed the code when I made it modular and also how I change the mouse listener. I fixed that and pushed to master so now it should work 100%. I am going to start writing unit tests so that when something breaks its super obvious. I think there are a couple changes to make before we launch to the public but nothing super substantial. Also downloaded jasmine and will begin writing unit tests tomorrow on most functions. 

##Sunday June 26th 
I worked only an hour today and I was mostly looking into the merge of a pull request. On the merge the data was longer than the timer so I was working on pinpointing what I could do to change how we activate the next button. 

## Friday June 24th
The websockets broke on bitnami today so I spent some time trying to figure out why it would suddenly stop working. We changed to another service. While I was waiting to change services, I was working on getting the extra pages such as demographics and nasa to save data and also make the next button work on those pages. The issue was that those pages didnt have a page id and that we needed to handle mouse events diffrently. I also reintegrated the timer that was lost in a merge. Jordan and I checked that the site was up on the new server and that sockets worked and they did which was great and also wierd that they would stop working on the last server. 

## Thursday June 23rd 

Today I am working on condition 2. I don't think I can really advance the server issue and I am stuck on the modular js thing. I helped alice for the beginning of the day get up to date with master and fixed all issues in her git. She didn't have an ssh key so we set one up so she could pull from master. She also didn't have write permissions on the files she pulled down so I solved that with chmod. Then I showed her basic branching strategies, merge tools, and explained where we are in master. She kept getting old errors because she hadn't pulled down the most recent master. 


## Wednesday June 22nd 

Only worked 4 hours today because I was feeling pretty sick. I was mostly trying to figure out how to make the tests more modular. They are pretty much the same layout but have only slightly different variable. We should be able to use the same js file for all the speeds in each condition. However, the I can't get the js file to be read on page load with parameters. I think it must be something really dumb that I can't see because this should be pretty simple. I also found out that jquery does not work with current version of node. Heads up!! 

## Tuesday June 21st

I forgot to add a couple of pages from Alice's push and added the last page and debugged all changes that came with that. I added the new data files that Alice emailed to me and double checked that everything worked. I then pushed to the server. I tried to resolve the server socket polling issue which I think has to do environment variables in deploy because the app works in localhost. I tried to switch from pm2 to nodemon because I used nodemon to serve up files on my local computer so I thought it might be the reason that the sockets were not working. However, once I did that I got a 503 message and when I tried to switch back to pm2 I was still getting a 503. It turns out the aws was down and I am not sure why that happened. Reached out to Jordan to see what is going on. Hopefully bitnami support can help.  

## Monday June 20th
Worked for all/most of the day on resolving merge conflicts and putting up the site. There were a lot of conflicts and I spent an or two trying to resolve them before I had to scrape them and start over. I also debugged any issues that might have come up during the merge and finally I pushed on to the bitnami site. There is a socket polling error which I have yet to figure out but it is so so so close. 

## Sunday June 19th
Finished things with Data collection. Double checked that it collected data from various users and started looking at the analysis js files to see what we could use or what we need to change. 

## Friday June 17th 
I began the day by looking how the data was being saved on the page. I am not familiar with redis so I figured out how to pull down the data with the built in experimentr commands. However, these commands were giving me an [object object]. I decided to save all the data as a string instead . I found out the only step that was wrong was how we were saving it to the database. I figured out how to save it in the following way HMSET key --> postId field --> pageId which would get you the data by each page. So if I wanted to look at the data from user1 on the debrief page I would just type into the server  HMGET 'user1' 'debrief'. The only problem now is when I try to pull.sh in that information it doesnt parse any of the information and concatenates it so it isn't an object that works for data collection.  It looks like this 

{\"postId\":\"ipk58nld\",\"time_start_experiment\":1466192637709,\"workerId\":\"da\",\"pageId\":\"consent\",\"time_start_websocketTest\":1466192647214,\"time_end_demo\":1466192686397,\"time_diff_demo\":null,\"time_end_experiment\":1466192691461,\"time_diff_experiment\":53752,\"timestamp\":1466192691482}"

Currently working on making the pull.sh save it as a json object that would look like this  {userId:user1{consent: data1, condition1: data2, debrief: data3  }} Or something like that. 

## Thursday June 16th 
Finished reworking the visualization to do a push/slide method instead of loading the whole file and moving it over.With this method I wrote a method that checks if the anamoly is present. I noticed that the data was written so that every second of the visualization had an anomoly and so we had to start rewriting the code. We also figured out a way to load all the files together so we only have one callback function instead of several. I started looking at the steps we needed to take to make sure that the project was ready to deploy. Most functions are done/ready (all buttons work, data loads, data is saved, can find if anomoly is present). However, I found out that the server side code was not giving me the right data. It would return an [object object ] which I couldn't access. I ended the day there. 


## Wednesday June 15th

Worked on figuring out how to know what data is visible because my original way of doing it was wrong. Jordan and I talked about it and realized there is a trivial way of doing it if we change how we are drawing the path on the screen which would probably fix the lagging issue. Was working on changing that with Alice. 

## Tuesday June 14th 
Field Trip!


## Monday June 12th
Today I was working on getting the first condition up and running. I created a naming system, made sure the click listeners were working.  I also changed the redis listeners to distinguish between click and button events. I then worked on creating an anomaly checker to see if the path on the screen contains an anomaly and sending that to the backend. My aws password and username were compromised today so I had to spend an hour on the phone with them this morning. 

##Friday June 10th 
I was working on getting all individual components of working together: click listeners that write to redis, highlighting errors, and multiple types of event listeners. I got stuck on how to detect an error within the region chosen. 


## Thursday June 9th
I was having issues bringing the selection to the front and had to meet with Jordan to figure the issue out. Instead of using the selection tool that I was using we used the svg brush which took very little time to implement and looks good. Additionally, I found out that we were importing the data twice so I changed the code so that we import data only once. I tried to make it so we only have one line path which we take a snap shot of. This seemed to work for the most part but I could not figure out how to bring the snapshot path to the font. I will put that on the to do list. 

##Wednesday June 8th 
Selection now snaps to region if user is selected only within one region . I also helped alice with waffle.io, entering a pull request, and explained node. Next goals are to snap to the region with the most area highlighted if the user accidentally highlights two sections. 

## Tuesday June 7th 
Working on highlighting errors within graph. Right now I can highlight any part of the visualization but now I am trying to get it to work only in the seclected section. 


## Monday June 6th 
Working on integrating the webpage within a Hit. Tried to use api libraries to do it through node but I was getting errors from aws. The only way that it works is to create a survey link. Moved on to working on the visualizations. 

## Thurs and Friday June 2nd and 3rd

Reformatted data into redis and worked on starting and stopping mouse recordings when you start and stop the module. 

> Hey Sam! I think these updates may be a little stale, but nice work getting everything up and running last week. Let's see if we can figure out Alice's JS bug that's causing the visualization to lag, and then integrate her stuff with yours to do a test run of the complete experiment end-to-end. 

> Hi, Not sure what you mean by stake?? 

###Wednesday June 1st, 2016
Created websockets that communicate all mouseevents and times those events occured. All that needs to happen with the websockets is for those events to be saved into the redis database. I also spent a chunk of the morning trying add to the blocked-works.json file but we dont need to use it! 

###Tuesday May 31st, 2016 
The reasons that the app was not working is that one of the dependencies was not installed, redis was not being recognized, and the app was trying to use a port that was already in use. I Fixed all node dependency issues, figured out how to run redis and the redis client, and changed the port. Any version of our app must use port 3000. This can be changed in app.js. The website is up and running!! 

The app is now also connected to master on github so we will just have to pull when we need to update we can just pull from terminal and it will continue to run. 

Data goes to redis server as a hash. figured out how to access test data. 

###Friday May 27th,2016 

I uploaded all the files and configured the apache server on the bitnami cloud. here is the link to the project http://ec2-54-82-244-201.compute-1.amazonaws.com. The website isn't up but restarting apache doesn't give me any errors. I need to look at error logs but I think I am pretty close to having the site up. Other thoughts, I think it would be cool to have this link to github. 

> JORDAN: Awesome work, Sam! Can you give me a little more detail on what you mean by "have this link to github"? Do you mean having the bitnami cloud pull the latest stable version from the repo?

> SAM: Hi, yes that's exactly what I was thinking. On Heroku, another service that I was trying to use, once you update the master branch on the repo it automatically goes into production. It seems very efficient and streamlined. 

> JORDAN: Does something like <https://gitlab.com/> solve this? I think Bitnami has existing hooks for this...

###Thursday May 26, 2016

Figured out how to use external d3 libraries within node framework and also loaded a node example in a module. Tried to deploy on modulus, heroku, and bitnami. Modulus does not have support for redis. I cannot sftp into bitnami, and I am currently trying to debug heroku. Lane suggests using digitalOcean but I don't have a credit card to use to get my github free trail. 