<details>
<summary>Table of Contents</summary>

- [Introduction](#introduction)
- [First Row of Buttons](#first-row-of-buttons)
- [Mutations](#Mutations) 
 

</details>

## Introduction
We are just starting on this example and its documentation... more coming soon 


The QGridLayout is used to layout other widgets in a grid according to x, y like coordinates.
Unlike other widgets but like other layouts mutating QGridLayout after widgets have been added to it is frought, so the example
buttons open new windows for each new variant on layout.

You can find the code at will be fixed soon: https://github.com/russ-hensel/qt5_by_example/blob/main/tabs/basic_widgets/tab_q_push_button.py



an image would be nice. <!-- This text is hidden and won't appear in the rendered wiki -->

 

Because the code for an exercise is largely tucked away under self we often localize some of the code with things like
<pre>
no_formatting here 
</pre>
more_text 

## First Row of Buttons
Once a layout is created it can be difficult to modify ( mutate ) it by too much, particularity removing widgets.  So each button here creates a new top level widget to begin a whole new layout.  We do several different layouts, the last being the most general.  

The buttons all call code in GridWindow, an are labeled with the name of the method called.

As an experiment we had chat_xxx create most of the code for the first button which we adjusted a bit to fit into our framework.  The code is not in the style we like but is typical of example code on the web.  In the last button we refactor this code into our style.

The second button is pretty much the first button, but we only build one row on our grid.

For the third button we have added a trick that we have found useful.  Widget on a grid do not always layout the way you would expect because of some smarts built inot the layout.  To suppress this we can add spacer widgets ( QSpacerItem ), which are invisible as a new top row, this seems to"stabilize the grid.".  We almost always use this trick on our grids. 

The fourth button is a reprise of the first but with the code refactored into our style.  We have not stabilized this layout, in practice we would.  We may put in this code but comment it out.

## Mutations
Mutations do not work as easily with layouts, and we do not implement any content here.
 
 
  
 