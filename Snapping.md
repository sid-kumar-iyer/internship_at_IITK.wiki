**Working**

After applying houghline on the parent image we get a set of lines for each line in the image.
Snapping helps in converting each set of lines into a single line.



**INPUTS for snapping.py**

Path = path to the folder where your images are stored (you can also choose which extension image you want to take)

        thresh_bin=10                   ( granularity of  r_mod )
        range_thresh=0.05            (granularity of angle)

        Extension: the extension of image file you want to include

**Parametres for houghline**

lines = cv.HoughLinesP  
(  
img,  
r_granularity=0.1,  
theta_granularity=.001,  
threshold=10,  
minLineLength=10, 
maxLineGap=10,  
)

lines is a list of all data which contain all the lines of houghline output in the form of:  
[x1,y1,x2,y2]


All points related to an image saved in a json file name **wts.json**

**Format of data in wts.json:**
[ label, x1, x2, y1, y2, default weight_of_line ]



***


**PROCESS**

First we apply probabilistic houghline on the image to get the raw structure of the image.  
After that we iterate through each line from the dataset and form bins.  
Bins are a list of set of lines having approx same  slope and are within a proximity.  
Now we take out parameters of bins and derive alphas of each line in the bin.  
The last step includes partitioning of alphas within a bin.  
After deriving all this we can use these alphas to form points and thus we get our final result by plotting them.     



![image](https://github.com/sid-kumar-iyer/internship_at_IITK/blob/master/IMG_20180801_185430.jpg?raw=true)
![image](https://github.com/sid-kumar-iyer/internship_at_IITK/blob/master/IMG_20180801_185503.jpg?raw=true)