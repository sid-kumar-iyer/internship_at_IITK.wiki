**Working**

This module helps in finding the width of each line in the parent image.
It calculates the weights by using the concept of difference in pixel value in the image at each line.
Some samples are taken on each line and the pixel difference is recorded within a certain threshold and thus weights
are recorded and the final weighted is calculated by taking the mean of sampled weights.   



**INPUTS for weightsnew.py**

An input file wts.json from snapping.py

chk= weight threshold for checking if weightvalue is too high 

x=bnd(  
i=first_values_from_data
,inc_r=.5,(granularity of r )  
thresh_wt=0.3,(threshold for the pixel value)  
img=img,  
sample=5,(number of samples to be taken on a line)  
dis_value=3 (default value for weight if we go beyond the image size)  
)  

**Format of data in final.json:**
[ label, x1, x2, y1, y2, weight_of_the_line ]



***


**PROCESS**

To start with we take each line from the data set and jump to that particular pixel in the original image(box+thresh).  
Now on this line we take a n number of samples.  


Example:  
If we take a point on a line we calculate the pixel value there by the method of interpolation and   
start moving in the normal direction till we get a threshold difference in pixel values.  

  
In this way we calculate the values of n samples taken on the line and take their average/2 which becomes the width of the   wall.      


![image](https://github.com/sid-kumar-iyer/internship_at_IITK/blob/master/IMG_20180801_191811.jpg?raw=true)
![image](https://github.com/sid-kumar-iyer/internship_at_IITK/blob/master/IMG_20180801_191824.jpg?raw=true)