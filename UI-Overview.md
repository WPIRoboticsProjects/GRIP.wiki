## Interface Tour
The main window primarily consists of three views:  the preview, the palette, and the pipeline.

![GRIP views](https://cloud.githubusercontent.com/assets/3857381/11023110/ad713db2-863d-11e5-8f47-a277ff9276e3.jpg)


## Palette

This is where you can search for operations to add to your pipeline. You can add a new step to your pipeline by clicking on an operation in the palette.

![1](https://cloud.githubusercontent.com/assets/3964980/11086684/a65c5eea-8821-11e5-8d3a-8eae4348f06b.png)


***


## Pipeline
The most important of the three views is the pipeline.  The pipeline shows you a diagram of all of the steps, sockets, and connections in your pipeline.


### Steps

A step is an instance of a computer vision operation in a pipeline.  A step can do an operation such as Gaussian blur, threshold, or detect lines.

Steps have inputs on the left and output on the right.  Inputs and outputs include both Mats (images) and other parameters such as blur radius and threshold values.

![io](https://cloud.githubusercontent.com/assets/3964980/11086827/e536ebb6-8822-11e5-9fd3-d51324d131b7.png)

You can remove a step or change its position in the pipeline using the small buttons 

![dr](https://cloud.githubusercontent.com/assets/3964980/11086876/5b2a9dd6-8823-11e5-8323-7161f60ea53b.png)


### Socket Controls

Most inputs can be set with some sort of control.  As an example, the "Blur" operation has a slider for changing the blur radius.

![input](https://cloud.githubusercontent.com/assets/3964980/11086533/17597ff8-8820-11e5-8ee9-8926edc76c52.gif)

### Connections

Inputs such as images are often passed into a step from the output of a previous step.

You can make a connection between two steps by clicking and dragging sockets (as shown below).  It can be deleted by clicking either of the sockets.

![connection](https://cloud.githubusercontent.com/assets/3964980/11086219/e493e3ae-881c-11e5-9df2-685ffb9243f2.gif)


### Preview Buttons

  Preview buttons look like this:
![Preview button](https://cloud.githubusercontent.com/assets/3857381/11023298/e5243a5c-8642-11e5-9307-167f0bc40878.jpg)

The preview button toggles a view of the image at that step in the pipeline.  For example, a simple image filter like a Gaussian blur would have a preview that displays the result after the image is passed through the Gaussian blur filter.  You can use the preview to see what the data looks like after each step to help debug your algorithm.


***


## Preview

This is where you can see the previews of certain outputs.  Click the preview button ![Preview button](https://cloud.githubusercontent.com/assets/3857381/11023298/e5243a5c-8642-11e5-9307-167f0bc40878.jpg)
 next to an output to make it show up in the preview pane.

If you change the inputs of a step (such as by moving a slider), you can see the results change in real-time..

![2](https://cloud.githubusercontent.com/assets/3964980/11086685/a665e870-8821-11e5-9660-f2f47d01a29c.png)
