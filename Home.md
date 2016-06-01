# Welcome to the Weather Graphs wiki!
![LamiaWeather.com Logo](http://www.lamiaweather.com/images/logo.png)

 
**_v1.4_**  
The most updated version of the Graphs, as running on my [website](http://www.lamiaweather.com)  

**What's new in 1.4**   
Details box added below the graphs. It shows max and min values of the chart.  
Solar graph is properly plotted now.  
Small bug fixes, like page title properly changes on new chart plot.   

***  

**_v1.3_**  
- Solar graph added for the stations who measure solar power. The graph utilizes a different log file so make sure that your server has that particular file too.  
- Bug fixes  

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

**What logs do I need for this script to work?**  
The script is using the xxxxlgcsv.csv* and xxxxxvantagelogcsv.csv* files to plot those graphs. The last one is used only for the solar graph, so you won't need it if your weather station doesn't measure solar power.  

*_xxxx will be replaced by month and year, e.g. 52016lgcsv.csv_  

Depending on the selection you have made on Weather Display (previous screenshot), additional .csv files will be created. So if 10 minutes selection is checked on WD, the additional logfile created will be xxxxlgcsv10.csv. If you choose 30 minutes in WD, then the filename will look like xxxxlgcsv30.csv.

**Where are those logs? I can't find them!**  
The actual files are located in the logfiles folder, inside the wdisplay folder. In a typical WD installation that should be  
`c:\wdisplay\logfiles\`  

**Those logs are not auto-uploaded on my server. Bumper, I cannot use your script!**  
Wrong! You can and you will. Those files are not uploaded automatically, that is true, but WD has a builtin feature to upload extra files on your server. Refer to the WD website for more information.  
Additionally there a couple more solutions out there, like using an FTP client which detects changes in a specific folder and uploads the changed files. I am personally using this old **freeware** version of such a client. [You can download it from my dropbox](https://www.dropbox.com/s/09k4yek7zh4omq0/flsetup.exe?dl=0)

## Graphs Setup
 The configuration files are in the `js/` folder. There are two JavaScript files, one in English language and one in Greek. The English version is the `weathergraphs.js` while the Greek one is `weathergraphs-gr.js`. 
There is no need to use both of them, unless you are running a Greek website.   
Open them with your favorite text editor, I recommend Notepad++, and edit the settings that are found on _line 25_.  

`var station = 'LamiaWeather.com';`  
`var files = "csv/";`  
`var version = "10";`   
`var solar = "1";`  
`var detailsbox = "1";` 

1. Replace station with your personal weather station name. This is something that will show up on the graph, so choose wisely. 
1. Be careful with the files folder. Make sure you have chosen the proper folder and **always** remember the trailing slash, or nothing will show up!  
1. The version depends on your Weather Display settings, so choose accordingly. If your software creates 10 minutes logs, choose 10, 30 for 30mins logs and 60 for 60mins logs.
1. Solar should be 1 for those of you who have a solar panel installed and 0 for the rest.  
1. The details box shows chart's max and min value of Y-axis. That means that if Temperature chart is plotted, the box will show the month's high and low Temp value. Use 1 to enable the feature globally and 0 to disable it if you don't like it.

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
