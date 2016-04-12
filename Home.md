# Welcome to the weathergraphs wiki!

Welcome to the wiki page. All settings shown below have to be applied to each individual file. I am sorry for this but this is how it was created in the first place. Expect this to change in future versions.

## Weather Display Setup

The following setup page is a must go if you wish the graphs to work properly. Remember to activate the .csv file creation process in your WD.  
Settings are located in Setup>log Files

![WD Settings](http://www.euacosmos.com/vf/github/weathergraphs/screenshots/wd_settings.jpg)

## Graphs Setup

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
