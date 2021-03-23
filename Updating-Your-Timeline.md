# For SR

## Making Changes to Data

Continue to make changes to the content of the timeline in your Google sheets document. If the timeline app is set to access data from the Google sheet, changes should appear immediately (see instructions for clearing your cache). 

If the timeline app is set to access data from a file, see alternate steps for [downloading data](#downloading-data) below. 

## Downloading Data
1. Make a **copy** of your spreadsheet as a back-up. Delete the previous backup file to keep your digital carbon footprint light. 
1. To **create the data file**, select the "Export Data" menu item in Google Sheets (should be last menu item), then "Export JSON data for this sheet." 
1. A script will run in the background that converts the Google spreadsheet into the JSON (Javascript Object Notation) format. A pop-up will appear with a **preview** of the data. 
1. Click "Download" to **download** the file. 
1. **Email** this file to AT. 


## How to Create Permalinks for your Media and other URLs

To increase the permanence of the links and images you use in the timeline:

1. Copy the url of your source or image. If you are copying an image, make sure the url ends in a file format for images (e.g. ``.png``, ``.jpeg``, ``.gif``, etc.)
1. Visit the Internet Archive's [Way Back Machine](https://web.archive.org/).
1. In the lower-right corner, where it says "Save Page Now," paste in the url you copied.
1. After a few seconds, a copy of the original source will be captured and a permanent page created. This page will have a url that references both the date of capture and the original source. Copy this url from your browser's address bar.
1. In your data source, replace your original link with this new permalink. 

# For AT

If this is the first time you are setting up the custom timeline, complete the steps in [Prepare WordPress](#prepare-wordpress) first. Otherwise, proceed with the following steps.

## Switching Data Sources
1. Log in to WordPress and enter the Dashboard.
1. Download the most current version of ``timeline.html`` from this [repository](https://github.com/dhc-barnard/hh-timeline). The easiest way to do this is to visit the [raw file](https://raw.githubusercontent.com/dhc-barnard/hh-timeline/main/timeline.html). Then right-click and select "Save As."
1. Open this file with a [plain text editor](https://www.w3schools.com/html/html_editors.asp). Do NOT use Word or Docs to open or edit this file because it will add formatting that will break the code.  
1. Find the line in the code where the timeline is created: 
```
    timeline = new TL.Timeline('timeline',
          'https://docs.google.com/spreadsheets/d/lotsoflettersandnumbers/pubhtml', options);
``` 
1. Replace the url with either the url to the data file (e.g. ``"https://website.org/wp-uploads/data.json"``) or the link to the public url for you Google spreadsheet. 
    1. To get the public url of your Google spreadsheet go to File > Publish to the Web. Then copy the link provided, which ends in ``.../pubhtml``.
    1. IMPORTANT: Do not use the link that ends in ``/edit`` as this will give anyone access to edit your data file. 
1. Save your file ensuring that the file name remains ``timeline.html``.
1. Follow the directions for [Replacing a data or script file](#replacing-a-data-or-script-file).   

## Switching Script Sources

The site is currently using a local copy of a javascript file to load the timeline in order to provide custom text on the loading screen. Eventually, you will need to replace references to this script with KnightLab's updated script.

1. Log in to WordPress and enter the Dashboard.
1. Download the most current version of ``timeline.html`` from this [repository](https://github.com/dhc-barnard/hh-timeline). The easiest way to do this is to visit the [raw file](https://raw.githubusercontent.com/dhc-barnard/hh-timeline/main/timeline.html). Then right-click and select "Save As." 
1. Open this file with a [plain text editor](https://www.w3schools.com/html/html_editors.asp). Do NOT use Word or Docs to open or edit this file because it will add formatting that will break the code. 
1. Find the line(s) in the code near the top where the javascript file is loaded: ``<script src="urltosource"></script>`` .
1. Replace the source (i.e. "src") url with either the url to the script file or the link to KnightLab's script file (e.g. ``<script src="https://cdn.knightlab.com/libs/timeline3/latest/js/timeline.js"></script>``).
1. Save your file ensuring that the file name remains ``timeline.html``.
1. Follow the directions for [Replacing a data or script file](#replacing-a-data-or-script-file). 

## Replacing a data or script file
Login to WordPress and enter the Dashboard.

1. In your Dashboard, go to Media > Library and select the file you will be replacing. 
1. In the pop-up, there will be an option to "Replace media: Upload a New File." If you are not seeing this option, ensure that the Enable Media Replace plugin is active and working. 
1. Click on "Upload a new file" and choose the new file. 
1. Leave all other settings at default (Replacement Options: Just replace the File; Date Options: Keep the date) and ignore the warning about file type. 
1. Click Upload.

If you are not seeing changes immediately, try clearing your cache or doing a "hard refresh." Websites and browsers store (aka cache) files on your local device to make future loading quicker. Your browser may be showing you an older version of the web page. To force it to show you the newest version you can do a "hard refresh" which clears the browser's cache for only that page. In Chrome On a Mac, hold `command` and `shift` then press `R`. In Chrome on a PC, use `ctrl` and `F5`. For other browsers, see additional [shortcuts](https://www.documate.org/automation/what-is-a-hard-refresh-how-to-do-a-hard-refresh-in-any-browser/).

## Prepare WordPress

You only need to to complete these steps once to set up WordPress for your custom timeline. 

1. Log in to WordPress and enter the Dashboard.
1. To **change how upload URLS are created**, go to Settings > Media and uncheck the box for "Organize my uploads into month- and year-based folders." Save changes.
1. To **install plugin to allow replacing media**, go to Plugins > Add New. In the search box, search for "[Enable Media Replace](https://wordpress.org/plugins/enable-media-replace/)." Install and Activate the plugin.
1. To **install plugin to allow uploads of JSON files**, go to Plugins > Add New. In the search box, search for "[File Upload Types by WPForms](https://wordpress.org/plugins/file-upload-types/)." 
    1. Install and Activate the plugin.
    1. In your list of Plugins, find "File Upload Types" and select "Settings."
    1. Scroll to the bottom of the screen where it says "Add custom file types." For file type add ``JSON``, for MIME type add ``text/plain``, and for extension write ``.json``. Save settings.
1. To  **add custom timeline to site**,
    1. Download the most current version of ``timeline.html`` from this [repository](https://github.com/dhc-barnard/hh-timeline). The easiest way to do this is to visit the [raw file](https://raw.githubusercontent.com/dhc-barnard/hh-timeline/main/timeline.html). Then right-click and select "Save As."
    1. In WordPress, go to Media > Add New and upload the ``timeline.html`` file. 
    1. If you plan to use a local data file, also add ``covid.json``. 
    1. To ensure that the data file was uploaded to the correct url, click on "Edit" and verify that File URL is set to ``https://yoursite.org/wp-content/uploads/filename`` where filename is the full name of the file, including the file extension. 
    1. To **embed the timeline**, edit the page and navigate to where you want the timeline to appear. Add the following html:
``<iframe src='https://www.url-to-your-site/wp-content/uploads/timeline.html' width='600' height='600' frameborder='0'></iframe>``
Adjust width and height as desired. 

## Making Changes to the Number of Groups

You can continue to add additional groups to the data on the Google spreadsheet. However, the style for this timeline currently accommodates only five groups. If you need to add groups, you will need to update the CSS accordingly. 