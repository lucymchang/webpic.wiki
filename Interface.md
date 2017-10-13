*webpic* serves as a wrapper for Google Forms, allowing users to interact with an image in a browser and send data as a Form submission into an associated Google Sheet.

**For a working example, visit: https://www.ocf.berkeley.edu/~luchang/webpic/example**

To view collected data from the example in real time, visit: https://docs.google.com/spreadsheets/d/1ag88baUw2dVWqyNwnoD0wjA1gOGlFA1Dbeg4Av3mjCE/edit?usp=sharing

---

# User interface

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/applet.png" width="70%">

When first initializing *webpic*, the first image in folder of images is displayed on the right-hand side of the page (1).

Each intended measurement (length, position, or count) is considered to be one step in the workflow.  This means that each field in the associated Google Form is one step (see [Setup](https://github.com/lucymchang/webpic/wiki/Setup) for more information).

Instructions for completing each step are displayed on the left-hand side (2) and may be accompanied by an optional image to provide clarification, diagrams, or examples (3).

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/diagram.gif">

The user then draws a line or places points on the image in order to complete the step.  They would then advance to the next step (or revisit a previous one) using the displayed buttons (4) or by pressing the Enter key.

Upon completion of the final step and clicking submit, measurements appear as a new entry in a Google Sheet (see [Setup](https://github.com/lucymchang/webpic/wiki/Setup)) and the image automatically advances to the next image in the folder.  Future 

Additional features include the ability to skip a step (5), which would as "undefined" in the Google Sheet results, and the ability to zoom in to a region of the image by holding down a number key corresponding to magnification power (e.g., the 4 key magnifies the image 4x) (6).

---

# Accessing data

Google Forms stores form submissions in 

<img src="https://github.com/lucymchang/webpic/blob/master/wiki/img/results.gif">