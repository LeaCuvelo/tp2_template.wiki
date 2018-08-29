This document explains the data process acquirement which provides all the data, and shows in our browser app.
 
To undestand the flux and how the app works, here is a sketch of the comunications, and we will explain it each module separatily. 

![Flux of data acquirement](https://github.com/LeaCuvelo/tp2_template/blob/master/Pictures_Wiki/app_flux.jpg)

1. When the user start the app, the first process which run in background is _process.py_, this process is in charge of create Samples every second and save in our DataBase, the helper _DataBase.py_ provides all methods to interact with _samples.sql_, create the connection with the sql database and return the models serialized.
   This is posible thanks to our controller _app.py_ which executes the controller of index.html

2. The next step in our flux is the interaction with the user, we can set up the frequency of refresh of the app (only the frequency of refresh, that means the requests which send to our server Flask-App.py- not the frequency of create samples and store in db, that frequency always is 1 second.

3. Finally the JavaScript file _sensor.js_ contains all the logic for the interaction to the user
* Take the value selected by the user (1,2,5,10,30,60) and starts a _setInterval_ to repeat each x seconds the request to Flask, and get the callback to renderize in our _index.html_ the appropriate values.

[setInterval() function information](https://www.w3schools.com/js/js_timing.asp)







