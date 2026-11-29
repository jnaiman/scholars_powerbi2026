---
layout: default
title: "PowerBI Walkthrough #1 -- Basic Bar Chart"
---

<style>
/* keep screenshots and long links inside narrow (phone) screens */
.content img { max-width: 100%; height: auto; }
.content a { overflow-wrap: anywhere; }
/* Notes that sit beside a screenshot and point at a spot in it.
   top: is the note's vertical centre as a % of the image height. */
.img-annot { position: relative; display: inline-block; max-width: 100%; }
.img-annot img { display: block; max-width: 100%; height: auto; }
.img-annot .note { position: absolute; left: 100%; margin-left: 24px;
  transform: translateY(-50%); width: max-content; max-width: 400px; }
.img-annot .note.side { max-width: 380px; }
@media (max-width: 900px) {
  .img-annot { display: block; }
  .img-annot .note { position: static; transform: none; display: block;
    margin: 6px 0 0; max-width: none; width: auto; }
}
</style>

## Summary

This walkthrough will walk us through making a simple barchart with the corgis dataset. We'll move onto some more complex charts after that.

### Notes for instructors

Example file is the "Dashboard1, SP25" file in the "IS457 Prep Materials (SP25)" Workspace in outlook.

Things that can go wrong:

1. Students are unable to connect to the URL listed below (error can be something like "name already exists") on this screen:

   <div class="img-annot">
     <img style="border:1px solid #000000" src="images/image11.png" width="369" alt="Power BI connection form with 'Connection settings' (Link to file selected, 'File path or URL' box) and 'Connection credentials' fields, including 'Connection name' set to 'Connection' and 'Authentication kind' set to 'Anonymous'.">
     <span class="note" style="top:59.5%">← try imputing a new connection name</span>
     <span class="note" style="top:86.5%">← try setting the authentication to Anonymous</span>
   </div>

   You can also have them try downloading the CSV file and then uploading it themselves.

2. Students may have issues on the "loading" screen once they make the connection with the data. For this, you can have them wait a while, or if it takes a very long time to load, you can have them refresh the loading screen and do the process again.

## Opening up PowerBI (online, free version)

Be sure you are using the Chrome browser for this exercise! (Other browsers may work, but at present, Firefox is a bit buggy).

With our UIUC microsoft account, we all have access to the web version of PowerBI. If you're on Windows, you can also download a Desktop version with slightly more options, but *we will be using the online version only for this workshop*.

If you're in your outlook mail online, you can find the PowerBI app by clicking on the "Apps" logo on the left-panel:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image7.png" width="281" alt="Outlook on the web with the Apps icon selected in the left panel, opening a 'Find an app' panel of Microsoft apps; the cursor hovers over the Power BI icon, labeled 'Power BI'.">
  <span class="note side" style="top:18.8%">Search for "power" in the "Find an app" search bar and it should pop up if you don't see the icon right away.</span>
</div>

You can right-click and "Pin" the PowerBI app for easy access:

<img style="border:1px solid #000000" src="images/image25.png" width="184" alt="Pinning the PowerBI web app so it shows on your left sidebar in Outlook online.">

Alternatively, you can click on the link for PowerBI online and then just make sure you sign in with your UIUC credentials: [https://app.fabric.microsoft.com/home?experience=power-bi](https://app.fabric.microsoft.com/home?experience=power-bi)

This link is also on the syllabus and the Module 1 and Module 3 pages of the workshop website.

Once opened you should see something like the following (though you may/may not have any Reports/Workspaces listed if this is your first time opening PowerBI):

<img style="border:1px solid #000000" src="images/image18.png" width="624" alt="Interface for initial opening of the PowerBI web version.">

## Workspaces, Reports, and Data Models

There are three main "concepts" that we'll be messing around with when we use PowerBI.

1. [Reports](https://learn.microsoft.com/en-us/power-bi/consumer/end-user-reports): For the purposes of this workshop, we will be spending most of our time thinking about the reports as our main space to create visualizations with our data. This is what we'll spend most of our time.
2. [Workspaces](https://learn.microsoft.com/en-us/power-bi/consumer/end-user-workspaces): Are a way to collaborate with others on our visualizations. For the most part we'll be working in class on "My Workspace" but we'll also look at how to add workspaces to collaborate with our group, and you all will have access to our class workspace (view only) to get the example PowerBI files.
3. [Semantic Models](https://learn.microsoft.com/en-us/fabric/data-warehouse/semantic-models): For the purposes of this workshop, we can think of these as a way for us to modify the data we want to use for our visualizations through using Excel-like/Google-sheets-like commands (it can get a lot more technical though if you read the documentation!).

## Making a New Report

Click on the green "New Report" button to make a new report.

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image19.png" width="239" alt="Green 'New report' button with a plus sign.">
  <span class="note side" style="top:42.3%">This button should be in the upper left corner of the "main" PowerBI view.</span>
</div>

Next, click on the option "Paste or manually enter data" from the 2 options below (if more than 2 options are shown, look at the next step):

<img style="border:1px solid #000000" src="images/image24.png" width="624" alt="Power BI 'Create' page with a 'Build your first report' banner and, under 'Add data to start building a report', two options: 'Paste or manually enter data' and 'Pick a published semantic model'.">

This may take you to another screen and/or this screen with 4 options may appear:

<img style="border:1px solid #000000" src="images/image20.png" width="624" alt="'Add data to start building a report' screen with four options: 'Excel (Preview)', 'CSV (Preview)', 'Paste or manually enter data', and 'Pick a published semantic model'.">

Ultimately, you want to click on the "CSV (Preview)" option.

You can:

1. Download the CSV linked under "Data" on the Module 3 page and upload it
2. Or pass the following URL: [https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/refs/heads/main/corgs_per_country_over_time_columns_2020.csv](https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/refs/heads/main/corgs_per_country_over_time_columns_2020.csv)

If passing the URL, you can paste it in the URL location:

<img style="border:1px solid #000000" src="images/image3.png" width="613" alt="'Connect to data source' page for a Text/CSV file, with 'Link to file' selected and the raw.githubusercontent.com UIUC-iSchool-DataViz URL pasted into the 'File path or URL' box.">

In either case, be sure to check the following things:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image11.png" width="307" alt="Connection settings form where 'Connection name' (currently 'Connection') should be changed to something unique and 'Authentication kind' should be set to 'Anonymous'.">
  <span class="note" style="top:61.3%">← connection name should be something unique</span>
  <span class="note" style="top:88.6%">← authentication kind should be anonymous</span>
</div>

Then, click on the green "Create" button at the bottom of the "Preview file data" page that shows up:

<img style="border:1px solid #000000" src="images/image6.png" width="252" alt="Bottom of the 'Preview file data' page showing part of a data table of zeros above 'Cancel' and a green 'Create' button.">

After this, you should see a "Loading Data" screen that takes a moment to get going. Once the data is loaded you should see an interface pop up like so:

<img style="border:1px solid #000000" src="images/image17.png" width="624" alt="Empty Power BI report editor reading 'Build visuals with your data', with the 'File' menu at top left, 'Filters' and 'Visualizations' panes, and the 'Data' pane listing the corgs_per_country_ov... table.">

The first thing we want to do is change the name of our report. Click on the "File" option.

Then save it in "My workspace" and give it a useful name (Like "Dashboard1, SP25").

<img style="border:1px solid #000000" src="images/image13.png" width="624" alt="'Save your report' dialog with 'My workspace' selected and 'Dashboard1, SP25' entered as the report name, plus 'Save' and 'Cancel' buttons.">

This should automatically give you the "View" of your report, but there is nothing there just yet!

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image26.png" width="237" alt="Report toolbar with the pencil 'Edit' button.">
  <span class="note side" style="top:32.3%">Click on the "Edit" button in the top bar to be able to edit your report.</span>
</div>

This should take you back to your original view, but with the name of the report changed to "Dashboard1, SP25":

<img style="border:1px solid #000000" src="images/image21.png" width="624" alt="Empty Power BI report editor now titled 'Dashboard1, SP25' at the top and in the left navigation bar, with the Filters, Visualizations, and Data panes.">

## Make a Bar Chart

Now we will make a simple bar chart with our dataset.

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image5.png" width="167" alt="Visualizations pane under 'Build visual' with the cursor on the 'Clustered column chart' icon, which shows its name in a tooltip.">
  <span class="note" style="top:27.1%">← click here on "Clustered column chart"</span>
</div>

Now, on the data tab click on the "Years" and "United States" check boxes. You'll get a not-great-looking chart (feel free to resize it):

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image2.png" width="441" alt="Report editor after checking 'Years' and 'United States' in the Data pane: both appear under Y-axis as 'Sum of Years' and 'Sum of United States', and the chart shows only one tall bar for years and one short bar for the United States.">
  <span class="note" style="top:80.0%">← United States Column</span>
  <span class="note" style="top:96.5%">← Year Column</span>
</div>

To get this to look a bit better, we need to specify that we want the Years to be on the x-axis:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image10.png" width="170" alt="Visualizations pane with the clustered column chart selected, 'Years' now in the X-axis field and 'Sum of United States' in the Y-axis field.">
  <span class="note" style="top:83.3%">← drag the "Sum of Years" to the X-axis (it will change to just plain "Years")</span>
</div>

Let's add in the "United Kingdom" column. You can do this by dragging the "United Kingdom" column from the "Data" panel to the "Visualizations" panel.

<img style="border:1px solid #000000" src="images/image23.png" width="485" alt="Data pane with 'United Kingd...' checked and outlined in red, and a red arrow pointing to the new 'Sum of United Kingdo...' entry under Y-axis below 'Sum of United States'.">

Now we have a plot that compares the number of corgis born as a function of time. But there are several things wrong with this plot:

<img style="border:1px solid #000000" src="images/image12.png" width="624" alt="Unformatted clustered column chart titled 'Sum of United States and Sum of United Kingdom by Years', with small axis text, light blue US bars peaking above 600 around 2000, and similar dark blue UK bars that stay under 100.">

For example:

* The axis labels are too small, as well as the axis tick-marks, and the legend text
* The y-axis title is a mess, as is the overall title of the plot
* The difference in colors between the United States and the United Kingdom is not great

Let's fix all of these!

To fix visual attributes, click on the little "Format visual" icon at the top of the "Visualizations" tab:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image14.png" width="228" alt="Visualizations pane with the paintbrush 'Format visual' icon outlined in red, above the 'Visual' and 'General' tabs.">
  <span class="note" style="top:34.5%">← the little "paint" icon here</span>
</div>

For each item, we can click on the "Visual" tab and modify text, and text size:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image22.png" width="188" alt="'Format visual' pane on the 'Visual' tab with the 'X-axis' section expanded; under 'Title', the font size box (set to 12) is outlined in red.">
  <span class="note" style="top:90.6%">← set this to something like 20</span>
</div>

Same thing for the "Values" of the x-axis:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image15.png" width="212" alt="X-axis 'Values' settings with the font size box (set to 9) outlined in red, next to the 'Segoe UI' font menu.">
  <span class="note" style="top:34.8%">← set this to something like 12 or 18</span>
</div>

Do a similar type of thing for the y-axis but also set the "Title text" to something nicer:

<img style="border:1px solid #000000" src="images/image4.png" width="229" alt="Y-axis 'Title' settings with the toggle 'On' and 'Title text' set to '# of Corgis'.">

Click on the "Columns" dropdown to pick a new color for our 2nd column:

<img style="border:1px solid #000000" src="images/image8.png" width="120" alt="'Columns' settings with 'Series' set to 'Sum of United Kingd...' and the 'Color' picker set to pink, with 'Transparency' at 0%.">

Click on "General" → "Title" to change the title text:

<img style="border:1px solid #000000" src="images/image9.png" width="168" alt="'Format visual' pane with the paintbrush icon, the 'General' tab, and the expanded 'Title' section outlined in red; the title 'Text' box begins 'Number of Corgis Bo...'.">

Finally, we want to re-name our variable names so they show up nicer in the legend. To do this, go back to "Build Visual" panel and click on the little down-caret symbol and then on "Rename for this visual":

<img style="border:1px solid #000000" src="images/image16.png" width="241" alt="'Build visual' pane with the dropdown arrow on the 'Sum of United States' Y-axis field opened and 'Rename for this visual' outlined in red.">

Remove both of the "Sum of" from each of the starts of the names.

Be sure to save, and then click on "Read View" at the top to see the final view of our visualization:

<img style="border:1px solid #000000" src="images/image1.png" width="624" alt="Finished chart in reading view titled 'Number of Corgis Born over Time', with a '# of Corgis' y-axis, a 'Years' x-axis from 1920 to 2020, blue United States bars peaking above 600 around 2000, and pink United Kingdom bars that stay under about 75.">
