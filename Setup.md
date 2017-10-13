Below are step-by-step instructions for setting up a custom *webpic* project.  If you have any questions, please email changlm at si dot edu.

* Requirements
* Download *webpic* files
* Setup
    * Step 1.
    * Step 2.
    * Step 3.
    * Step 4.
* Adding diagrams
* Accessing results

## Requirements

Initiation of a *webpic* project requires:
* web hosting through a server that supports PHP
* a Google Drive account

Users must have internet access to submit data.

## Download *webpic* files

Download compressed *webpic* files by clicking the download button [here](https://github.com/lucymchang/webpic/blob/master/webpic1.0-20171010.zip) (version 1.0, 943 KB, 10/10/2017). Or clone the files with the latest updates from the [*webpic* folder](https://github.com/lucymchang/webpic/tree/master/webpic) in this repository.

## Step 1. Create a Google Form

To begin setup, create a new [Google Form](https://www.google.com/forms/).  *webpic* is functionally a wrapper for a Google Form, providing an interface with additional features to aid in submitting and storing data.  For a general overview on how to use Google Forms, click [here](https://gsuite.google.com/learning-center/products/forms/get-started/).

Populate this form with **short answer** format questions, where each question represents one column (or one field) in your resulting data table.

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/forms.png" width="80%">

In addition to the user-generated data, two additional entries must be created, which will be used by *webpic* to record metadata:
* **image**, which collects the file name being viewed, and
* **scale**, which records how much the image has been resized to fit in the applet viewing area.

The Google Form created for the example can be viewed [here](https://docs.google.com/a/berkeley.edu/forms/d/1gIQgFDxJWClwS8n9Yjv_fG5S5OrcoNkDJU0fkeDgEv8/viewform).

## Step 2. Copy the page source

Once you are satisfied that the form contains all the fields necessary for your research project, preview your form using the button in the upper-right corner of the page.  You should then see the Form without editable fields.

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/preview.png" width="80%">
<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/rightclick.png" width="80%">

Next, view the page source for the Form in preview mode.  Often this can be done by right-clicking the page (shown above for Chrome) or selecting the appropriate option from the View menu.  For instructions on how to view the page source for various browsers, click [here](https://www.computerhope.com/issues/ch000746.htm).  Once the source is viewable, select and copy all the text.

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/source.png" width="80%">

## Step 3. Customize steps using the *webpic* Generator

Navigate to the [*webpic* Generator](https://www.ocf.berkeley.edu/~luchang/webpic/generator).  This page automatically detects the Google Form input fields and provides an interface to designate data types to collect, viewing order, and more.

Submit the source code of the form to

Drag and drop each item below into the order you would like the workflow to proceed.  Points may also be nested hierarchically under lines - this will constrain the placement of the point to that line.

Each item contains the following options:
* **Title** This field populates the name of your step ("Step #. {Title}").
* **Type of data** (required) This field dictates what data will be collected. See step 1 of these instructions for brief descriptions of available options.
* **Description or instructions for this step** This text appears below the title of the step and serves as a place to describe the task.
* **Would you like a distance returned using this?** This option appears for steps of type Line or Point. For lines and points, you may choose to collect a distance along the length of the line or from the point to either another point or from the START or END of a line.

## Step 3. Copy generator output and update files

1. Replace map.json in the root directory with your own.
2. Place all images you would like processed in the images/ folder.

## Step 4. Host online

Upload the entire directory to a web accessible server that supports [PHP](http://php.net/) (if you are unsure, please contact your IT specialist).

As the files required to run *webpic* are small, storage requirements on the hosting server are generally dependent on the file size of the images to be analyzed.

# Instructions on including diagrams

If any step requires a diagram, name the file diagram{STEPNUMBER}.png and place in the root directory. This may be done at any point. If you are unsure of the step number, complete this item later. Diagrams will populate under the text instructions (see example site).

# Accessing results

Google Forms stores form submissions in a Google Sheet.  You can access this Sheet by revisiting the original form, clicking the tab for Responses, and clicking the green Sheet icon.

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/results.gif">