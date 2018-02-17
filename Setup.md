Below are step-by-step instructions for setting up a custom *webpic* project.  If you have any questions, please email changlm at si dot edu.

* [Requirements](https://github.com/lucymchang/webpic/wiki/Setup#requirements)
* Setup
    * [Step 1. Create a Google Form](https://github.com/lucymchang/webpic/wiki/Setup#step-1-create-a-google-form)
    * [Step 2. Copy the page source](https://github.com/lucymchang/webpic/wiki/Setup#step-2-copy-the-page-source)
    * [Step 3. Customize steps using the *webpic* Generator](https://github.com/lucymchang/webpic/wiki/Setup#step-3-customize-steps-using-the-webpic-generator)
    * [Step 4. Upload the site](https://github.com/lucymchang/webpic/wiki/Setup#step-4-prepare-the-site)
    * [Step 5. Navigate to your new project page](https://github.com/lucymchang/webpic/wiki/Setup#step-5-navigate-to-your-new-project-page)
* [Accessing results](https://github.com/lucymchang/webpic/wiki/Setup#accessing-results)
* [Instructions on including diagrams (optional)](https://github.com/lucymchang/webpic/wiki/Setup#instructions-on-including-diagrams-optional)

---

# Requirements

Initiation of a *webpic* project requires:
* web hosting through a server that supports PHP
* a Google Drive account

Users must have internet access to submit data.

# Setup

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

Submit the source code of the form to the input field on the Generator page and click "Submit Source".

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/generator.png" width="80%">

Boxes will appear corresponding to each Form field you created.  This is where you can provide for each step: a title for each step, instructions, and a [data type](https://github.com/lucymchang/webpic/wiki/Supported-data-types) designation so that the web applet can interpret and provide for the user the appropriate tool for data collection.

Drag and drop each box into the order you would like the workflow to proceed.  You may drag points onto lines to constrain the placement of the point to that line.

Once configuration is complete, copy and save the output text at the bottom of the page into a plain text file called "map.json" (make sure .json is the file extension and not .rtf, .txt, or anything else).

## Step 4. Prepare the site

* **Download** compressed *webpic* files by clicking the download button [here](https://github.com/lucymchang/webpic/blob/master/webpic1.0-20171010.zip) (version 1.0, 943 KB, 10/10/2017). Or clone the files with the latest updates from the [*webpic* folder](https://github.com/lucymchang/webpic/tree/master/webpic) in this repository.

* **Replace** map.json in the webpic directory with the map.json file you created in Step 3.

* **Place** all images you would like processed in the "images/" folder.

* **Upload** the entire webpic directory to a web accessible server that supports [PHP](http://php.net/) (if you are unsure about this, please contact your IT specialist).

## Step 5. Navigate to your new project page

You can now access and use the site from anywhere with internet connection at the location where the webpic directory was uploaded (e.g. https&#58;//hostname.edu/user/webpic).  The first photo from the "images/" folder will automatically load into the viewing screen on the right.  The site is now ready to collect data (see [this page](https://github.com/lucymchang/webpic/wiki/Supported-data-types) for ways of interacting with the site).

# Accessing results

Google Forms stores form submissions in a Google Sheet.  You can access this Sheet by revisiting the original form, clicking the tab for Responses, and clicking the green Sheet icon.

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/results.gif">

# Instructions on including diagrams (optional)

If you would like to include a diagram for any step, name the file diagram{STEPNUMBER}.png and place in the main webpic directory. This may be done at any point. If you are unsure of the step number, complete this item later. Diagrams will populate under the text instructions (see [example site](https://www.ocf.berkeley.edu/~luchang/webpic/example)).

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/diagram.gif">