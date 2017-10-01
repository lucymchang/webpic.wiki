# Instructions for setting up a *webmorph*-based project

Below are step-by-step instructions for setting up a custom *webmorph* project.  If you have any questions, please email changlm at si dot edu.

## Download *webmorph* files

Download compressed *webmorph* files [here](https://www.ocf.berkeley.edu/~luchang/webmorph/generator/webapplet0.9-20161017.zip) (version 0.9, 1 MB, 10/17/2016). Or clone the files with the latest updates from the [*webmorph* folder](https://github.com/lucymchang/webmorph/tree/master/webmorph) in this repository.

## Step 1. Create a Google Form

*webmorph* is functionally a wrapper for a Google Form, providing an interface with additional features to aid in submitting and storing data.  For a general overview on how to use Google Forms, click [here](https://gsuite.google.com/learning-center/products/forms/get-started/).

Create a new [Google Form](https://www.google.com/forms/).  Populate this form with **short answer** format questions, where each question represents one column (or one field) in your resulting data table.

<img src="https://github.com/lucymchang/webmorph/blob/master/wiki/img/forms.png" width="80%">

## *webmorph* supports the collection of a variety of data types

### Line

collects the *distance* of the line drawn
(image of each)

### Point

you will be able to choose whether this collects the *position* of the point on the image (x,y) or a *distance* relative to a reference point (either the endpoint of a line or another point).  The placement of this point can be constrained to a line.

### Count

collects the number of points placed

In addition to the user-generated data, there must be two entries required by *webmorph* to collect metadata: **image**, which collects the file name being viewed, and **scale**, which records how much the image has been resized to fit in the applet viewing area.

## Step 2. Customize steps using the *webmorph* Generator

Navigate to the [*webmorph* Generator](https://www.ocf.berkeley.edu/~luchang/webmorph/generator).  This page automatically detects the Google Form input fields and provides an interface to designate data types to collect, viewing order, and more.

(Image of clicking view form.)

https://www.computerhope.com/issues/ch000746.htm
Chrome: Right-click and select "View Page Source"
Firefox
Internet Explorer
Safari

Submit the source code of the form to

Drag and drop each item below into the order you would like the workflow to proceed.  Points may also be nested hierarchically under lines - this will constrain the placement of the point to that line.

Each item contains the following options:
* **Title** This field populates the name of your step ("Step #. {Title}").
* **Type of data** (required) This field dictates what data will be collected. See step 1 of these instructions for brief descriptions of available options.
* **Description or instructions for this step** This text appears below the title of the step and serves as a place to describe the task.
* **Would you like a distance returned using this?** This option appears for steps of type Line or Point. For lines and points, you may choose to collect a distance along the length of the line or from the point to either another point or from the START or END of a line.

## Step 3. Copy generator output and update files

Replace map.json in the root directory with your own.
Place all images you would like processed in the images/ folder.

## Step 4. Host online

Upload the entire directory to a web accessible server that supports PHP (if you are unsure, please contact your IT specialist).

# Instructions on including diagrams

If any step requires a diagram, name the file diagram{STEPNUMBER}.png and place in the root directory. This may be done at any point. If you are unsure of the step number, complete this item later. Diagrams will populate under the text instructions (see example site).