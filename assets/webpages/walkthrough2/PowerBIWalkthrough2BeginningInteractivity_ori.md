---
layout: default
title: "PowerBI Walkthrough #2 -- Beginning Interactivity (original dataset)"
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
.img-annot .note.arrow-only { margin-left: 12px; }
/* .from-top: top: is the note's TOP edge (for notes stacked close together) */
.img-annot .note.from-top { transform: none; max-width: 440px; }
/* .stack: several notes in one block, one under another */
.img-annot .note.stack { line-height: 1.35; }
.img-annot .note.stack > span { display: block; }
.img-annot .note.stack > span + span { margin-top: 8px; }
/* Side-by-side layouts (screenshot on the left, text/screenshots on the right) */
.wt-row { display: flex; flex-wrap: wrap; align-items: flex-start; gap: 24px; margin-bottom: 1em; }
.wt-row.wide-gap { gap: 44px; }
.wt-col { flex: 1 1 280px; }
.wt-col p:first-child { margin-top: 0; }
@media (max-width: 900px) {
  .img-annot { display: block; }
  .img-annot .note { position: static; transform: none; display: block;
    margin: 6px 0 0; max-width: none; width: auto; }
  .img-annot .note.arrow-only { display: none; }
}
</style>

## Summary

The focus of this walk through is to build on our barchart and make it interactive. We will use the same dataset we used to make the simple barchart in Walkthrough #1. We'll run into some issues however -- in our next Walkthrough, we'll look into how we need to modify the data for "better" interactivity.

<details markdown="1">
<summary><strong>Notes for instructors</strong> (click to expand)</summary>

Example file is the "Dashboard2, SP25, Starting Interactivity (unpivoted dataset)" file in the "IS457 Prep Materials (SP25)" Workspace in outlook.

</details>

### Notes on Setup

**Be sure you are using the Chrome browser for this exercise!** (Other browsers may work, but at present, Firefox is a bit buggy).

## Review from Walkthrough: Basic Bar Chart

Last Walkthrough we built our first plot in PowerBI -- a simple bar chart with the number of corgis born over time for 2 countries:

<img style="border:1px solid #000000" src="images/image2.png" width="624" alt="Power BI report in view mode showing the bar chart 'Number of Corgis Born over Time', with United States (blue) and United Kingdom (pink) bars by year from about 1920 to 2020 and '# of Corgis' on the y-axis; US births peak near 600 around 2000.">

A few things we didn't do were add some interactive filtering and, therefore, have to worry about the format of our "Years" column.

Looking forward, we probably also want to be able to select for different Countries to plot, and maybe even want to show the data on a map.

It turns out we'll have to modify our data a bit to get this all to work, but let's see how far we can get with our current data "as is".

## Adding interactivity

Let's start by making the plot a little smaller on our workspace in order to add in some controls. Note, you *may* have to hit the "Edit" button if you are in view mode:

<img style="border:1px solid #000000" src="images/new_editbutton.png" width="624" alt="Power BI report toolbar for 'Dashboard2, SP25, Starting Interactivity (unpivoted dataset)' with the 'Edit' button (pencil icon) outlined in red, next to File, Export, Share, Explore and Subscribe.">

Let's assume we want to put our plot on top and our controls on the bottom:

<img style="border:1px solid #000000" src="images/image13.png" width="624" alt="Power BI edit view with the 'Number of Corgis Born over Time' bar chart resized to fill only the top portion of the page, leaving empty space below; the Visualizations and Data panes are open on the right.">

### Adding Slider for Years: Introduction to Slicers

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/newlicer.png" width="158" alt="Visualizations pane under 'Build visual' with the Slicer icon (a small table with a funnel) outlined in red.">
  <span class="note side" style="top:26.8%"><p></p><p>Let's add some interactivity by allowing the user to select which years to visualize. We can do this with the "Slicer" visualization (in the "Visualizations" side panel).</p><p>Note: we want plain slicers, not "button" or "list" slicers.</p></span>
</div>

When we insert a slicer, we'll see a "blank" slicer appear on our visualization:

<img style="border:1px solid #000000" src="images/image9.png" width="624" alt="A blank slicer placed below the bar chart, showing a grey placeholder list of checkboxes and the message 'Select or drag fields to populate this visual'.">

In the visualization panel, we need to add a "Field" in order for the slicer to know what to slice. This is similar to how we added columns to plot in our bar chart:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image6.png" width="206" alt="Visualizations pane with the slicer's 'Field' well now containing 'Years'.">
  <span class="note" style="top:56.8%">← Drag and drop (or click) on the "Years" column to add a slider for the years.</span>
</div>

You should now see a slider that you can choose a set of Year values between and your bar chart should update:

<img style="border:1px solid #000000" src="images/image5.png" width="384" alt="Bar chart filtered to the years 1963 to 2009, with a 'Years' range slider below it showing those start and end values and two draggable handles.">

There are several things we probably want to change on this slider. If you click on the "Format Visual" panel, you'll see several different visual parameters pop up:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image15.png" width="146" alt="Visualizations pane with the 'Format visual' (paintbrush) button outlined in red, showing the Visual tab sections 'Slicer settings' (with 'Options'), 'Slicer header' (On), 'Values', and 'Slider' (On).">
  <span class="note from-top stack" style="top:55.1%">
    <span>← select if you want "between" (default) or "less than"/"greater than" type sliders (leave as defaults)</span>
    <span>← font size/color/etc of slider title (Years) -- you probably want to increase the font size</span>
    <span>← font size/color/etc of slider value text (numerical years) -- you probably want to increase font size here too</span>
  </span>
</div>

After modifying the size and placement of our slider, we can make a little space to get ready to try to add some other interactive elements/plots:

<img style="border:1px solid #000000" src="images/image12.png" width="616" alt="Bar chart above a smaller, resized 'Years' slicer with larger text, moved to the lower right and set to 1963 and 2009, leaving empty space on the left for more elements.">

One thing to note here: this is a *numerical* slider -- i.e. it does not "know" that the "Years" column is representing a date. We'll worry about this in our next Walkthrough.

Now, let's try adding some other interactive elements and see how we run into some issues that will point to how we need to modify our data in order to make it "friendly" to the types of plots we want to make.

### Attempt #1: Adding a Country Slicer

We might be tempted to try to add in another slicer in order to pick different country columns. We'll run into some issues, but first let's see what happens.

I'll add a slicer and then drag some random country columns over:

<div class="img-annot">
  <img style="border:1px solid #000000" src="images/image3.png" width="420" alt="A slicer with the fields 'Switzerland', 'Spain' and 'Serbia' in its Field well; the slicer lists numeric values (0, 1, 2, 3, 4, 6) as checkboxes instead of country names.">
  <span class="note side" style="top:48.8%; max-width:240px">We can immediately see issues -- the selections I'm allowed are individual <em>values</em> of the three countries I've selected and not the ability to select individual country names. This points to an issue with how our data is formatted for this kind of plot.</span>
</div>

### Attempt #2: Adding in a Map Visualization

Another thing we would probably like to be able to do is add a map visualization to show some summary info about the total number of corgis born in each country.

<div class="wt-row">
  <img style="border:1px solid #000000" src="images/image14.png" width="172" alt="Visualizations pane under 'Build visual' with the shape map icon outlined in red.">
  <div class="wt-col">
    <p>Start by adding in a "Shape Map" visualization to your plotting space.</p>
    <p>You should see a little "empty map" icon pop up on your page:</p>
    <img style="border:1px solid #000000" src="images/image4.png" width="214" alt="An empty Filled map visual showing a grey placeholder map graphic and the message 'Select or drag fields to populate this visual'.">
  </div>
</div>

If you click on the "Visualizations" panel, you'll see several options for where we can potentially add different fields to plot:

<div class="wt-row wide-gap">
  <div class="img-annot">
    <img style="border:1px solid #000000" src="images/image1.png" width="226" alt="Filled map field wells in the Visualizations pane: 'Location', 'Legend', 'Latitude' and 'Longitude', each reading 'Add data fields here'.">
    <span class="note arrow-only" style="top:36.6%">→</span>
    <span class="note arrow-only" style="top:42.3%">→</span>
  </div>
  <div class="wt-col">
    <p>However, if we drag over a few countries, we'll see that they don't really fit to their appropriate place on the map:</p>
    <div class="wt-row">
      <img style="border:1px solid #000000" src="images/image11.png" width="154" alt="Filled map field wells with 'Russia' and 'Slovenia' added under 'Location' and 'Spain' under 'Legend'.">
      <img style="border:1px solid #000000" src="images/image8.png" width="263" alt="Filled map titled 'Russia and Spain' with legend 'Spain 0', showing a few small blue shaded regions in central and southern France rather than the countries named in the fields.">
    </div>
  </div>
</div>

This is again telling us something important about our data -- it is not in the right shape!

## Moving forward

What we need to do next is to reformat our data a bit so its in a better "shape" for the kinds of visualizations that we want to do. For this, we'll need to download Excel and do some fancy things in Power Query to get our data into the format that we need.

Head on over the [Walkthrough #3](../walkthrough3/PowerBIWalkthrough3FormattingDataforBetterViz.html) to learn more about this!
