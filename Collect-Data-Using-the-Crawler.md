In order to gather data for the model, a crawler was written in Node.js. This crawler visits the data source, [basketball reference](http://www.basketball-reference.com/play-index/plus/), using WebdriverIO (which utilizes the Chromedriver Plugin). Since basketball reference has the functionality on their pages to download data as CSV format, the crawler simply runs the code to invoke this process. 

One of the caveats of using this relatively simple method is the automatic naming convention for downloaded files. Files of the same name will be automatically renamed to have a different numeric component (i.e. helloworld.txt and helloworld (1).txt). This convention is limited to number 99, thus more than 100 files of the same folder will start being overwritten. The easy hack around this, is to download 100 files to one folder, and then the next 100 to another folder, so on and so forth. Since most years and number of line ups have <25,000 data points, switching folders only has to happen a few times maintaining the efficacy of the crawler.

##To Run
First make multiple folders which will hold the downloaded files, it is helpful to use a convention surrounding year and line up size (i.e. data/2015/3man). To run the crawler simply pass in the following parameters: 

`node crawler/lineup.js [download_folder_path] [start_entry] [end_entry]`

This will run the crawler, and download all files to the `[download_folder_path]` of data points from `[start_entry]` to `[end_entry]`. For example, 

`node crawler/lineup.js data/2015/3man 10000 15000`

will download the 5,000 data points to the folder. IMPORTANT: the maximum amount of files which can be downloaded to a folder and prevent overwriting is 100, so the start and end must be within 10000 of each other (there are 100 entries per page). Some of this will require visiting the [basketball reference](http://www.basketball-reference.com/play-index/plus/) site and manually looking at how much needs to be downloaded.



