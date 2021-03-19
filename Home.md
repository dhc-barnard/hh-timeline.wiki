# For SR

## Making Changes to Content

Continue to make changes to the content of the timeline in your Google sheets document. 

## Preparing the Updated Data
When you are ready to update the timeline on the website, make a copy of your spreadsheet as a back-up (e.g. "Back Up Copy of COVID timeline - KnightLab version"). Delete the previous backup file to keep your digital carbon footprint light. 

To create the data file, select the "Export Data" menu item in Google Sheets (should be last menu item), then "Export JSON data for this sheet." A script will run in the background that converts the Google spreadsheet into the JSON (Javascript Object Notation) format. A pop-up will appear with a preview of the data. Click "Download" to download the file. 

Email this file to Anjali. 

# For AT

## Do Once
Log in to WordPress and enter the Dashboard.

### Adding custom scripts to site
Go to Settings > Media > Add New and upload the ``timeline.html`` file and ``covid-style.css`` file. 


### Change how upload URLS are created
Go to Settings > Media and uncheck the box for "Organize my uploads into month- and year-based folders." Save changes.

### Install plugin to allow uploads of JSON files
Go to Plugins > Add New. In the search box, search for "[File Upload Types by WPForms](https://wordpress.org/plugins/file-upload-types/)." Install and Activate the plugin.

In your list of Plugins, find "File Upload Types" and select "Settings."

In the search box, type "JSON" or scroll through the list to find "JSON." Check the box to enable uploads of the JSON file type. Save settings. 

### Install plugin to allow replacing media
Go to Plugins > Add New. In the search box, search for "Enable Media Replace." Install and Activate the plugin.

### Adding the first data file
Ensure that the file is named "covid.json". 

In your Dashboard, go to Media > Add New. Upload the covid.json file. 

To ensure that the file was uploaded to the correct url, click on "Edit" and verify that File URL is set to "https://healinghistoriesproject.com/wp-content/uploads/covid.json."

## Do Each Time
Log in to WordPress and enter the Dashboard.

### Replacing the data file
Ensure that the file you are uploading is named "covid.json". 

In your Dashboard, go to Media > Library. Select the "covid.json" file. 

In the pop-up, there will be an option to "Replace media: Upload a New File." If you are not seeing this option, ensure that the Enable Media Replace plugin is active and working. 

Click on "Upload a new file" and choose the new data file. 

Leave all other settings at default (Replacement Options: Just replace the File; Date Options: Keep the date) and ignore the warning about file type. Click Upload.

If you are not seeing changes immediately, try clearing your cache or doing a "hard refresh." Websites and browsers store (aka cache) files on your local device to make future loading quicker. Your browser may be showing you an older version of the web page. To force it to show you the newest version you can do a "hard refresh" which clears the browser's cache for only that page. In Chrome On a Mac, hold `command` and `shift` then press `R`. In Chrome on a PC, use `ctrl` and `F5`. For other browsers, see additional [shortcuts](https://www.documate.org/automation/what-is-a-hard-refresh-how-to-do-a-hard-refresh-in-any-browser/).

# Additional info

## Making Changes to the Number of Groups

You can continue to add additional groups to the data on the Google spreadsheet. However, the style for this timeline currently accommodates only five groups. 

## How to Create Permalinks for your Media and other URLs
