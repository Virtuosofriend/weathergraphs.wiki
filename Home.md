# Welcome to the Weather Graphs wiki!
  
**_v1.2_**  
Graphs are updated to version 1.2. This is a major update. You can continue to use the old version (1.0-1.1), which is completely working and you can find it under the master branch, but it will not be updated any more.  

**What's new in 1.2**  
- Brand new configuration file. The config is now unified, so you don't have to go over each file and edit settings.  
- One file for all the graphs. All graphs run on the same page using the jQuery magic.  
- Greek language translation added for the graphs. 

# **Configuration**
 
## Weather Display Setup

The following setup page is a must go if you wish the graphs to work properly. Remember to activate the .csv file creation process in your WD.  
Settings are located in Setup>log Files

![WD Settings](http://www.euacosmos.com/vf/github/weathergraphs/screenshots/wd_settings.jpg)

## Graphs Setup
 The configuration file is in the `js/` folder. There are two javascript files, one in English language and one in Greek. Open them with your favorite text editor, I recommend Notepad++, and edit the settings that are found on _line 25_.  

`var station = 'eCosmos.com/weather';`  
`var files = "csv/";`  
`var version = "10";`  

**Be careful with the files folder. Always remember the trailing slash, or nothing will show up!**  

***


**ver 1.0**
_Version 1.0 is obsolete after v1.2. Those instructions are listed here for anyone who is still using that old version of Weather Graphs. The version is still accessible using the master branch on this repository. If you haven't done it already, it is highly recommend to upgrade to v1.2_  

All settings shown below have to be applied to each individual file. I am sorry for this but this is how it was created in the first place. Expect this to change in future versions.

Line 42, month selector settings

![Settings 2](http://www.euacosmos.com/vf/github/weathergraphs/screenshots/settings_2.png)

`$webdir = 'csv/';`

Remember to change that to the folder where  your csv files are stored. Do not forget the trailing slash!  
_The month selector script is not mine, all credits go to the original coder._

***

Around line 215, there are the main settings of the script

![Settings 1](http://www.euacosmos.com/vf/github/weathergraphs/screenshots/settings_1.png)
  
   
The station name can be replaced by the title of your personal weather station.  
`var station = 'eCosmos.com/weather';`  

The next option is the folder where your .csv files are stored. Remember to include the trailing slash or the script will not work at all!  
`var files = "csv/";`  

Last but not least, the version can take the following options:
* **10:** stands for the 10 minutes csv files
* **30:** stands for the 30 minutes csv files
* **60:** stands for the 60 minutes csv files  
`var version = "10";`  

Now keep in mind that Weather Display provides two version of files. The default one is the 1minute that cannot be changed and you can choose between 10, 30 or 60 minutes as your custom file. Depending of the version you select on WD, make sure it matches the above setting. The script will auto-grey the rest of the options for your viewers.

## Some additional info
Choosing the 1 minute interval will cause some huge load problems for your page. It is highly unrecommended to do that. Of course the option is there but as you can see a nice little message pops up the first time someone selects the 1 minute button.  
As far as it concerns the wind direction page, the 1 minute option is disabled by default. You can undo that, but trust me that this graph <strong>will crash</strong> if you use that interval.  
  
The script will be supported in time, but don't be a damn annoyance about it. Remember Rome was not build in a day and we all have our real lives to deal with.
