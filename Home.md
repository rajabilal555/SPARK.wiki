# Welcome to the **SPARK** wiki!
## Contents
* [How to Add Statements to SPARK's Voice Recognition](#how-to-add-statements-to-sparks-voice-recognition)


## How to Add Statements to SPARK's Voice Recognition
**Steps:**  
1. Go to Settings Tab  
2. Press Add Statement/Command Button  
3. A Window will open, Select _input_ textbox and enter the Statement you would like to say to SPARK...  
4. Select the _combo box/drop-down list_, and Select the [type](#types) of Statement you would like...  
5. Then, enter the output you would like, which will be said/told by the bot i.e. Reply of the Bot...  
6. If you have selected Simple Statement type then you are done...  
7. If you have selected Command type then you need to know that there are some [variable's](#variables) which will be replaced by the program before speaking...

***
## Variables
These variables will be replaced by the program...  
* `%weather%` - This will be replaced with the current condition in the clients selected location. examples:"Sunny, Clear"
* `%temperature%` - This will be replaced with the current Temperature in the clients selected location. examples:""
* `%temperatureF%` - This will be replaced with the current Temperature(Fahrenheit) in the clients selected location. examples:"84 F"
* `%temperatureC%` - This will be replaced with the current Temperature(Celsius) in the clients selected location. examples:"24 C"
* `%location%` - This will be replaced with the clients selected location. example:"Karachi, Pakistan"
* `%time%` - This will be replaced with the current time on the client's PC...
* `%date%` - This will be replaced with the current date on the client's PC...
* `%name%` - This will be replaced with the client's name example:"Bilal Raja"
* `%firstname%` - This will be replaced with the client's first name example:"Bilal"
* `%lastname%` - This will be replaced with the client's last name example:"Raja"

**Note:** If you want a Variable to be added please add an [Issue](https://github.com/rajabilal555/SPARK/issues/new) with the tag 'Variable Request'

## Types:
+ Simple Statement:  
          This type is used to represent simple Replies...
+ Command:  
          This type is used to represent a Command i.e. to tell the weather which will be changed by the program before speaking as it is a variable...