# Welcome to the Weather Graphs wiki!
![LamiaWeather.com Logo](http://www.lamiaweather.com/images/logo.png)

 
**_v1.5_**  
The most updated version of the Graphs, as running on my [website](http://www.lamiaweather.com) .  
Refer to the homepage here, to read all the changes.
 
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
 The configuration files are in the `js/` folder. Open `weathergraphs.js` with your favorite text editor, I recommend Notepad++, and edit the settings that are found on _line 11_.  

`var lang = "en";`  
`var station = 'LamiaWeather.com';`  
`var files = "csv/";`  
`var version = "10";`   
`var solar = "1";`  
`var detailsbox = "1";` 

1. En for English or Gr for Greek language.
1. Replace station with your personal weather station name. This is something that will show up on the graph, so choose wisely. 
1. Be careful with the files folder. Make sure you have chosen the proper folder and **always** remember the trailing slash, or nothing will show up!  
1. The version depends on your Weather Display settings, so choose accordingly. If your software creates 10 minutes logs, choose 10, 30 for 30mins logs and 60 for 60mins logs.
1. Solar should be 1 for those of you who have a solar panel installed and 0 for the rest.  
1. The details box shows the statistical analysis for each graph plotted. If you don't want it, change the option to 0.

## Climate data Configuration

The details box is a new addition to the Graphs but it requires your input in order to work properly. Inside the `js/` folder there is a file named `weathergraphs_clima.js`. You need to edit this one, the same way you did before. The file is well documented with comment lines, so it will be no problem to fill it properly. 
You have to find out that information on your own. Do not keep my numbers because then you will compare your data to my city's historical data and the analysis will be wrong.

***

## Some additional info
Choosing the 1 minute interval will cause some huge load problems for your page. I advise strongly against that decision but at the end it's all up to you. Of course the option is there but as you can see a nice little message pops up the first time someone selects the 1 minute button.  
As far as it concerns the wind direction page, the 1 minute option is disabled by default. You can undo that, but trust me that this graph <strong>will crash</strong> if you use that interval.  
  
The script will be supported in time, but don't be a damn annoyance about it. Remember Rome was not build in a day and we all have our real lives to deal with.

***
## History  

**_v1.5_**  
- Completely changed the details box at the bottom of the graphs. You now can show real statistical analysis depending on your recordings, without use any custom Weather Display testtags.   
- Code cleaned up and removed the extra jQuery loading screen.  
- Solar graph is optimized to load faster (removed all the zero values from night time recordings).  
- Proper Greek translation including months and tooltips.  
- Bug fixes.  

**_v1.4_**   
- Details box added below the graphs. It shows max and min values of the chart.  
- Solar graph is properly plotted now.  
- Small bug fixes, like page title properly changes on new chart plot.    

**_v1.3_**  
- Solar graph added for the stations who measure solar power. The graph utilizes a different log file so make sure that your server has that particular file too.  
- Bug fixes  

**_v1.2_**  
Graphs are updated to version 1.2. This is a major update. You can continue to use the old version (1.0-1.1), which is completely working and you can find it under the master branch, but it will not be updated any more.  

**What's new in 1.2**  
- Brand new configuration file. The config is now unified, so you don't have to go over each file and edit settings.  
- One file for all the graphs. All graphs run on the same page using the jQuery magic.  
- Greek language translation added for the graphs. 
