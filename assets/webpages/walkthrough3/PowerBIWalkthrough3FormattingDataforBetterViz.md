---
layout: default
title: "PowerBI Walkthrough #3 -- Formatting Data for Better Viz"
---

<style>
/* keep screenshots and long links inside narrow (phone) screens */
.content img { max-width: 100%; height: auto; }
.content a { overflow-wrap: anywhere; }
/* small icons that sit inside a sentence */
.content img.inline-icon { vertical-align: middle; }
/* Side-by-side layouts.  .text-left: sentence on the left, screenshot on the
   right (as in the original Google Doc); .narrow: same width cap, any order.  --pt is how far down the text starts,
   measured from the top of the screenshot. */
.wt-row { display: flex; flex-wrap: wrap; align-items: flex-start; gap: 24px; margin-bottom: 1em; }
.wt-row.text-left, .wt-row.narrow { flex-wrap: nowrap; max-width: 660px; }
.wt-row > img { flex: none; }
.wt-col { flex: 1 1 280px; padding-top: var(--pt, 0); }
.wt-col p:first-child { margin-top: 0; }
@media (max-width: 900px) {
  .wt-row.text-left, .wt-row.narrow { flex-wrap: wrap; }
  .wt-col { padding-top: 0; }
}
</style>

## Summary

The focus of this walkthrough is to build on our barchart and make it interactive, but for real this time. In order to make this work, we have to do some data transformations using the downloaded version of Excel. Please note that the steps shown below are just *one* way of doing the types of data transformations that need to be completed to make our data more easily visualizable, there are other ways this can be accomplished!

<details markdown="1">
<summary><strong>Notes for instructors</strong> (click to expand)</summary>

Example file is the "Dashboard3, SP25, Interactivity with Pivoted Data" file in the "IS457 Prep Materials (SP25)" Workspace in outlook.

</details>

**Be sure you are using the Chrome browser for this exercise!** (Other browsers *may* work, but at present, Firefox is a bit buggy).

## Important setup information

For this exercise, you will need to have Excel downloaded in order to use the Power Query tool.

To do this follow the [instructions on the WebStore](https://webstore.illinois.edu/shop/product.aspx?zpid=2816) page for installing Microsoft Office. In particular:

1. Click on: [go.illinois.edu/office365](http://go.illinois.edu/office365)
2. Log in with your UIUC email address and credentials
3. Find "Install Office" or "Install and more" on the upper right of the screen and click on "Install Microsoft 365 apps":

   <img style="border:1px solid #000000" src="images/image1.png" width="624" alt="Microsoft 365 Copilot home page with the 'Install and more' button in the upper right highlighted and its dropdown option 'Install Microsoft 365 apps' (Install Word, Excel, PowerPoint, and more) highlighted.">

4. You can then click on the "Install Office" (or similar) button that pops up:

   <img style="border:1px solid #000000" src="images/image23.png" width="590" alt="Microsoft 365 'My account' page with the 'Install Office' button highlighted under the 'Office apps & devices' section.">

Excel should then be on your computer with an icon that looks something like: <img class="inline-icon" style="border:1px solid #000000" src="images/image22.png" width="40" alt="The green Microsoft Excel app icon.">

And when you click on the icon, you should see a spreadsheet view such as:

<img style="border:1px solid #000000" src="images/image18.png" width="624" alt="A new blank Excel workbook (Book2) open on a Mac, showing the Home ribbon and an empty grid of cells on Sheet1.">

You are now set up to use Excel later in this Walkthrough.

<details markdown="1">
<summary><strong>Notes for instructors: making Excel easier to see</strong> (click to expand)</summary>

The default toolbar/cells can be a small size. There are 2 options that can help.

First, use "Excel → Preferences → General" to change the fontsize of the cells:

<img style="border:1px solid #000000" src="images/image12.png" width="442" alt="Excel General preferences window with the 'Font size' setting next to 'Default font: Body Font' highlighted and set to 18.">

This does not help with the toolbar size (only cell size), but you can enable screen zoom with a set of keys (CTRL + scroll) on a Mac:

<img style="border:1px solid #000000" src="images/image40.png" width="542" alt="macOS Accessibility Zoom settings with 'Use scroll gesture with modifier keys to zoom' turned on and 'Modifier key for scroll gesture' set to 'Control', both highlighted.">

This way, you can at least zoom into specific elements on the toolbar.

</details>

## Review from Walkthrough: Beginning Interactivity (original dataset)

Last Walkthrough we added some interactivity, but not all of it worked in the way that we wanted:

<img style="border:1px solid #000000" src="images/image54.png" width="624" alt="Dashboard from last time: a 'Number of Corgis Born over Time' bar chart comparing United States and United Kingdom, a map of France titled 'Russia and Spain', a 'Years' slider set from 1963 to 2009, and a slicer titled 'Switzerland, Spain, Serbia' that lists numbers (0, 1, 2, 3...) instead of country names.">

In particular, we note that:

1. The Years slider doesn't take into account the "date" nature of the column (it doesn't make a huge difference here, but other datasets we work with may have full dates that we want to be able to deal with)
2. The map is not correct

To fix each of these, we need to transform our data before loading it into PowerBI for visualization.

## Data Organization -- What we have and what we need

Right now our data is stored in the following way with one column of Years and the rest of the columns representing the number of corgis born over time in each named (column) country:

<img style="border:1px solid #000000" src="images/image52.png" width="624" alt="Original Excel table in wide format: a 'Years' column (1917, 1918, ...) followed by one column per country (United States, Brazil, Russia, Japan, Vietnam, Germany, ...) holding the number of corgis born.">

We noted that the only interactivity that *kind* of worked was the Years slider -- this is because "Years" is its own column. This tells us that instead of having a table with each Country with its own column name we want something more like the following:

<img style="border:1px solid #000000" src="images/image45.png" width="476" alt="Target Excel table in long format with three columns: Date (1/1/17), Country (United States, Brazil, Russia, ...), and corgis born.">

The first thing to notice about this newly formatted table is that the "Years" has been transformed into a "Date" with proper date formatting.

The second thing we notice is that our countries and number of corgis born in each country has been "unwrapped" into one Country column, as has the number of corgis born. You can think of this as taking our original table and formatting such that for each unique combination of Date and Country, the number of corgis born for that Date and Country is listed in the "corgis born" column.

This is a format that "plays nicer" with PowerBI. Thinking ahead, a format like this allows us to plot from 3 columns -- Date, Country, and number of corgi's born -- and filter based on *conditions on these columns* (e.g. Country == United States, or, Date < 1/1/1950).

## Reformatting Our Data with Power Query

In this section, we will read in our original CSV file, and learn how to reformat it to the necessary format using Power Query.

### Step 1: Download original CSV file

First, you will need the original dataset. You can download this by right-clicking on the following link and using "Save As": [link here](https://github.com/UIUC-iSchool-DataViz/is445_data/raw/refs/heads/main/corgs_per_country_over_time_columns_2020.csv), or using the "Download" icon on the [github page](https://github.com/UIUC-iSchool-DataViz/is445_data/blob/main/corgs_per_country_over_time_columns_2020.csv) for this data, or from the "Data" link on the Module 3/4 page of the workshop website. Be sure to save this file locally as a ".csv" file (not a ".txt" file, or anything else).

### Step 2: Import Data into Excel with Power Query

Open up an Excel spreadsheet and click on the "Data" tab at the top, and navigate to the "Get Data (Power Query)" drop down menu, finally select "Get Data (Power Query)...":

<img style="border:1px solid #000000" src="images/image16.png" width="440" alt="Excel Data tab with the Get Data dropdown open and 'Get Data (Power Query)...' highlighted at the top of the menu.">

Now click on the "Text/CSV" option when it pops up:

<img style="border:1px solid #000000" src="images/image25.png" width="624" alt="Power Query 'Choose data source' dialog with the 'Text/CSV' option (Import data from a text or CSV file) highlighted among options such as Excel workbook, XML, JSON and Blank table.">

Browse and select your local download of the CSV file:

<img style="border:1px solid #000000" src="images/image15.png" width="624" alt="'Connect to data source' dialog for Text/CSV showing a 'Browse...' button and the selected local file 'corgs_per_country_over_time_columns_2020 (1).csv'.">

Then click on the green "Next" button at the bottom of the interface. This should give you the following preview of your data:

<img style="border:1px solid #000000" src="images/image37.png" width="624" alt="'Preview file data' dialog showing the CSV with a whole-number 'Years' column and one column per country, with Delimiter set to 'Comma' and Back, Cancel, 'Transform data' and green 'Load' buttons at the bottom.">

Before doing any transformations, let's see what this looks like if we just hit the green "Load" button at the bottom right of the screen:

<img style="border:1px solid #000000" src="images/image46.png" width="624" alt="Data loaded straight into Excel as a green-banded table with the Table ribbon tab active; it still has a 'Years' column plus one column per country (United States, Brazil, Russia, ...).">

This is basically just our CSV file, but color coded all fancy like, which is nice, but not exactly what we were going for.

We can edit our entry by clicking on the Data → Get Data (Power Query) → Launch Power Query Editor... set of buttons:

<img style="border:1px solid #000000" src="images/image39.png" width="422" alt="Excel Data tab with the Get Data dropdown open and 'Launch Power Query Editor...' highlighted.">

This should give us the following view of our data (which is also what we would get if we hit the "Transform data" button instead of the green "Load" button when we imported our data):

<img style="border:1px solid #000000" src="images/image33.png" width="624" alt="Power Query Editor showing the corgi query: the wide table with 'Years' plus one column per country, the formula bar, and the 'Query settings' panel listing Applied steps 'Source', 'Promoted headers' and 'Changed column type'.">

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:13px">
    <p>If you check out the "Query settings" panel on the right, you can click through each of the steps that were automatically applied to the data.</p>
    <p style="margin-top:85px">For example, the "promoted headers" step is where it is assumed that the top of our CSV file should be the names of each of our columns.</p>
  </div>
  <img style="border:1px solid #000000" src="images/image35.png" width="206" alt="Query settings panel listing the Applied steps 'Source', 'Promoted headers' and 'Changed column type'.">
</div>

### Step 3: Transform the Data in Power Query

Now we will go step by step through the following transformations:

<!--1. Create a date-type column from the Years column-->

#### Step 3.1: Format the Years Column

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:13px">
    <p>Right now, our Years column has a little "123" icon, which tells us that it is being treated as a number, not as a date-type object.</p>
  </div>
  <img style="border:1px solid #000000" src="images/image41.png" width="282" alt="Close-up of the 'Years' column header in Power Query showing the '123' whole-number type icon.">
</div>

Let's walk through the steps to transform this.

First, we want to add a "fake" month and day to the beginning of this so it reads something like "01/01/2017" as this is the basic format that Excel/Power Query expects for date-type objects.

We will do this by "tacking on" the string "01/01/" to the front of each of our Years entries.

But first, we need to transform this from a number to a string in order to concatenate anything in front of it.

<div class="wt-row narrow">
  <img style="border:1px solid #000000" src="images/image11.png" width="274" alt="Data type dropdown opened from the '123' icon on the Years column, with the '123' icon and the 'Text' option highlighted.">
  <div class="wt-col">
    <p>Click on the little "123" and select the "Text" icon from the drop down.</p>
    <p style="margin-top:38px">I recommend clicking the "add type conversion as separate step" so that you can see this explicitly in the list of "Applied steps":</p>
    <p style="margin-left:49px; margin-top:41px"><img style="border:1px solid #000000" src="images/image2.png" width="196" alt="Applied steps list now showing 'Source', 'Promoted headers', 'Changed column type' and the new 'Changed column type 1' step."></p>
  </div>
</div>

With the full Years column selected, let's add a prefix to our newly-turned-to-a-string column:

<img style="border:1px solid #000000" src="images/image48.png" width="578" alt="Power Query Transform tab with the Format dropdown open and 'Add prefix' highlighted, with a tooltip explaining it adds a specified text value to the front of each value in the selected column.">

Note, this might also look like:

<img style="border:1px solid #000000" src="images/image4.png" width="624" alt="Alternate, compact Transform ribbon layout with the Format dropdown open and the cursor on 'Add prefix'; the Years column now has a text (ABC) icon.">

Set the "fake" month and day prefix as:

<img style="border:1px solid #000000" src="images/image42.png" width="624" alt="'Prefix' dialog with '01/01/' entered in the Prefix box and the OK button.">

Hit "OK" and you should now see your updated data, and this "Added prefix" step to your Power Query view:

<img style="border:1px solid #000000" src="images/image36.png" width="624" alt="Power Query after the prefix step: the Years column now reads 01/01/1917, 01/01/1918, and so on, and 'Added prefix' appears at the bottom of the Applied steps list.">

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:143px">
    <p>Finally, we can now use the default transformation of the Years column into a date-type object:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image30.png" width="238" alt="Data type dropdown opened from the text (ABC) icon on the Years column, with the 'Date' option highlighted.">
</div>

Your new Power Query interface should show a little "Date" icon next to the Years column and this "changed column type 2" added to your "Applied steps" list:

<img style="border:1px solid #000000" src="images/image50.png" width="624" alt="Power Query with the Years column now showing a calendar (Date) icon and values like 1/1/1917, and the new 'Changed column type 2' step highlighted in Applied steps.">

#### Step 3.2: Unpivot the Table

The last step we need to do is "unwrap" our data so it is in three columns of date, column, and # of corgis born. This will be accomplished by "unpivoting" our table around our newly reformatted "Years" column.

To do this, select the "Years" column and then select Unpivot columns → Unpivot other columns

<img style="border:1px solid #000000" src="images/image17.png" width="624" alt="Transform tab with the 'Unpivot columns' dropdown open and 'Unpivot other columns' selected, with a tooltip explaining it turns all but the selected columns into attribute-value pairs.">

This will "unwrap" the rest of the columns around the Years column.

Your data should now look like a long 3-column table and your "Applied steps" should include this unpivoting step:

<img style="border:1px solid #000000" src="images/image13.png" width="624" alt="Unpivoted table in Power Query with three columns, Years (1/1/1917), Attribute (country names) and Value (corgi counts), and 'Unpivoted other columns' added to Applied steps.">

#### Step 3.3: Rename Columns

The final step in transforming our data will be to rename our columns into something that makes more sense than their default labels. You can just do this by clicking on each of the names and updating the names:

<img style="border:1px solid #000000" src="images/image43.png" width="624" alt="Power Query table with the columns renamed to 'Date', 'Country' and 'corgis born'.">

Note: do ***NOT*** use non-text characters (e.g. a "#" or a "&", and sometimes even numbers like "1") in column names as this [can lead to issues for PowerBI to read your data](https://community.fabric.microsoft.com/t5/Desktop/Why-is-my-first-row-not-being-used-to-name-columns/m-p/18804).

### Step 4: Load the Data into Excel

Finally, go to the "Home" tab, and hit the "Close & load" button:

<img style="border:1px solid #000000" src="images/image51.png" width="624" alt="Power Query Home tab with the 'Close & load' button highlighted.">

Your Excel spreadsheet should now look like:

<img style="border:1px solid #000000" src="images/image53.png" width="501" alt="Excel sheet with the loaded long-format table in three columns: Date, Country and corgis born.">

**Be sure to rename the sheet something memorable for ease of uploading in next steps.**

## Saving your Data for PowerBI

One important final step is to save our new table -- we can't forget this important step!

When we click save (or hit the "Save As" button <img class="inline-icon" style="border:1px solid #000000" src="images/image14.png" width="22" alt="Save As">) we are presented with some options:

<img style="border:1px solid #000000" src="images/image5.png" width="508" alt="Mac 'Save As' dialog with the file named 'example_corgs', saved to Downloads, File Format 'Excel Workbook (.xlsx)', and an 'Online Locations' button.">

It is perfectly fine to save locally! In fact, that is probably the easiest for this exercise.

You can also click on the "Online Locations" button and get an option to save in your "OneDrive". If you use the latter option, you'll just need to be sure to get the link to that Excel spreadsheet when we use this data in PowerBI (more on that in a moment). This can be a good option for folks working in a group with a shared OneDrive file -- just be sure the instructors are able to access any files that you upload there!

## Uploading New Data in PowerBI

Now, after all our hard work, let's visualize this data in PowerBI!

First, in your PowerBI workspace, create a new report:

<img style="border:1px solid #000000" src="images/image38.png" width="624" alt="Power BI workspace with the '+ New item' button highlighted and, in the New item panel, the 'Report' option (Create an interactive presentation of your data) highlighted.">

After selecting this, you'll want to select the "Excel (Preview)" option to upload your newly formatted data:

<img style="border:1px solid #000000" src="images/image55.png" width="624" alt="Power BI 'Build your first report' page with the 'Excel (Preview)' option highlighted under 'Add data to start building a report'.">

Now you can either select "Upload" or "Browse OneDrive", depending on whether you saved online or locally:

<img style="border:1px solid #000000" src="images/image27.png" width="624" alt="'Connect to data source' page for an Excel workbook with the 'Upload file' radio button and the 'Browse OneDrive...' button highlighted.">

Assuming you are uploading from your local save of your XLSX file, you can click on the green "Next" button when your data has been uploaded successfully:

<img style="border:1px solid #000000" src="images/image31.png" width="624" alt="'Connect to data source' page showing 'example_corgs.xlsx' with 'Upload successful (77.3 KB)' and a green 'Next' button at the bottom right.">

**If you get a "OneDrive cannot link" error**, you've got a few options. First, you can click on "view account" in the upper right corner or sign out and sign back in.

<img style="border:1px solid #000000" src="images/image24.png" width="624" alt="Power BI Home page with the Profile panel open and the 'View account' link highlighted above the 'Sign out' button.">

Or, you can just copy and paste the data using the "Paste and manual entry" option instead of uploading with Excel.

It is possible in your data preview that it will show you multiple queries/sheets to choose from -- you can click through until you find the one that has the data in the format that we created with Power Query:

<img style="border:1px solid #000000" src="images/image10.png" width="624" alt="Power BI 'Choose data' page with three sheets listed under Excel workbook and a preview of the long-format table with Date, Country and corgis born columns, plus a 'Create' button.">

Click on the "Create" (or "Transform data" then "Create") button when you've found the right sheet.

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:28px">
    <p>You should now see our "usual" PowerBI interface, and if you expand the "Data" section, you'll now see our newly-formatted columns:</p>
    <p>Be sure to save this report before starting to add plots!</p>
  </div>
  <img style="border:1px solid #000000" src="images/image9.png" width="169" alt="Power BI Data pane listing the table's fields: 'corgis born', 'Country' and 'Date'.">
</div>

### PowerBI Plot #1: Bar Chart with Interactive Sliders

After all of our hard work, we now have to remake our bar chart a little differently.

Let's first start by putting "Date" on the X-axis and "corgis born" on our Y-axis.

<img style="border:1px solid #000000" src="images/image7.png" width="624" alt="Power BI bar chart titled 'Sum of corgis born by Year' showing total corgis rising from the 1920s to about 1500 near 2015, with Date (Year, Quarter, Month, Day) on the X-axis and 'Sum of corgis born' on the Y-axis in the Visualizations pane.">

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:43px">
    <p>We note that we can select only the Year of our date, so let's do that now:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image20.png" width="272" alt="X-axis field well showing 'Date' reduced to only the 'Year' level.">
</div>

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:57px">
    <p>We note that by default, the total of <em>all</em> corgis born as a function of time is displayed. To display values per country, we can add the "Country" column as the field to our legend:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image3.png" width="200" alt="Visualizations field wells with Date/Year on the X-axis, 'Sum of corgis born' on the Y-axis, and 'Country' highlighted in the Legend well.">
</div>

Now though, if we look at our plot, it is a MESS -- this is because it is displaying *all* of the countries in our dataset with different colors:

<img style="border:1px solid #000000" src="images/image6.png" width="624" alt="Cluttered bar chart titled 'Sum of corgis born by Year and Country' with a long color legend of countries (Australia, Austria, Belarus, Belgium, ...) and many thin, faint, overlapping bars.">

Let's add a slicer to select just a subset of the columns to plot:

<img style="border:1px solid #000000" src="images/image21.png" width="624" alt="A Country slicer (Slicer icon and 'Country' Field highlighted in the Visualizations pane) with only Australia checked, so the bar chart shows just Australia's corgi births from the 1950s to 2020.">

We can click on the "Format visual" with our Slicer selected to see a few options. For example, we can use a dropdown menu instead of a vertical list if we want, or we can enable a "Select all" option.

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:72px">
    <p>We note that we can select multiple countries by clicking on CTRL (or Command on a Mac):</p>
  </div>
  <img style="border:1px solid #000000" src="images/image28.png" width="193" alt="Format visual pane for the slicer showing Slicer settings: Style 'Vertical list', 'Single select' Off, 'Multi-select with CTRL' On, and 'Show Select all option' Off.">
</div>

Let's re-try our plot with multiple countries selected:

<img style="border:1px solid #000000" src="images/image29.png" width="347" alt="Bar chart 'Sum of corgis born by Year and Country' with Australia, Austria and Belarus selected in the Country slicer below, each shown in a different color.">

Neat! We can also play around with more styles of this slider, like changing it into a dropdown or button slider instead. 

Let's also add a Slicer for our Date column as well for good measure:

<img style="border:1px solid #000000" src="images/image19.png" width="624" alt="Dashboard with a new Date slicer (12/30/1948 to 1/1/2020) whose calendar icon is highlighted, next to the Country slicer and the three-country bar chart.">

We'll note that now we can click on the little calendar icon to get a calendar picker as well as use the scroll bar to select time ranges. This is because we have reformatted our "Years" to "Dates" as a date-type object.

### PowerBI Plot #2: Mapping Options

<details markdown="1">
<summary><strong>Option 1: Filled World Map (soon to retire)</strong> (click to expand)</summary>

Let's finish up our new dashboard by adding in a world map to show where the countries are in relation to each other.

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:57px">
    <p>There are several map options, but let's click the "Filled map" (aka choropleth) map option:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image26.png" width="279" alt="Visualizations pane with the 'Filled map' icon hovered and its tooltip showing.">
</div>

Add the "Country" column as the Location, and add the "corgis born" column to the tool tips (it will automatically change to "Sum of corgis born"):

<img style="border:1px solid #000000" src="images/image49.png" width="624" alt="Filled map titled 'Sum of corgis born by Country' with Australia and parts of Europe shaded, alongside the bar chart and slicers; 'Country' in the Location well and 'Sum of corgis born' in the Tooltips well are highlighted.">

We notice that the 3 countries highlighted by our Country slicer show up on our map and if we hover over one of the selected countries, the total number of corgis born in that country appears:

<img style="border:1px solid #000000" src="images/image47.png" width="432" alt="Map tooltip over Australia reading 'Country Australia' and 'Sum of corgis born 891'.">

The last thing we want to do is to map the number of corgis born not just to the tooltip, but also to a color gradient displayed on the map.

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:72px">
    <p>To do this, we need to apply <a href="https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-filled-maps-choropleths?tabs=powerbi-desktop">conditional formatting</a>. First, click on the "Format visual" tab and then expand the "Colors" dropdown. You should see a "fx" type symbol – this means "function" or where we can make the colors follow a function of one of our variables:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image8.png" width="196" alt="Format visual pane for the map with 'Fill colors' > 'Colors' expanded and the 'fx' button next to the Default color highlighted.">
</div>

Once you click on this button, you'll see some options for how to format the color style. Select "Gradient" and expand the data entry to be able to select "corgis born" as the field to base the colormap on:

<img style="border:1px solid #000000" src="images/image44.png" width="481" alt="'Default color - Fill colors - Colors' dialog with Format style 'Gradient' and field 'Sum of corgis born' highlighted, running from a light blue lowest value to a dark blue highest value.">

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:72px">
    <p>While this map now shows the color as a function of the number of corgis born in total in each country, it is hard to see on the current default map:</p>
  </div>
  <img style="border:1px solid #000000" src="images/image32.png" width="351" alt="Filled map after applying the gradient, where the shaded countries are pale and hard to see against the light default basemap.">
</div>

Try something like "Dark" or "Aerial" style under the Map settings visual formatting options to make an easier to parse map:

<img style="border:1px solid #000000" src="images/image34.png" width="624" alt="Dashboard with the filled map switched to the 'Aerial' style under Map settings > Style, so Australia and the European countries stand out in blue on a dark satellite map.">

</details>


<details markdown="1" open>
<summary><strong>Option 2: Azure Map</strong> (click to expand)</summary>

<div class="wt-row text-left">
  <div class="wt-col" style="--pt:57px">
    <p>There are several map options, but let's click the "Azure Map" map option:</p>
  </div>
  <img style="border:1px solid #000000" src="images/azuremap.png" width="279" alt="Visualizations pane with the 'Filled map' icon hovered and its tooltip showing.">
</div>

Add the "Country" column as the Location, and add the "corgis born" column to the "Size" (it will automatically change to "Sum of corgis born"):

<img style="border:1px solid #000000" src="images/newmapazure.png" width="624" alt="Filled map titled 'Sum of corgis born by Country' with Australia and parts of Europe shaded, alongside the bar chart and slicers; 'Country' in the Location well and 'Sum of corgis born' in the Tooltips well are highlighted.">

We note that if we hover over a dot, we get a little tooltip with info about all of the corgis born in a particular country and if we click on that dot, the part of the barchart associated with that country is highlighted, assuming we have one of the countries selected from our first country-selection slider.

</details>

<br/>

There are several other steps that we should take before calling this our "final" dashboard including things like: updating font sizes, changing x/y axis and title names, etc. These are left as an exercise for the reader.
