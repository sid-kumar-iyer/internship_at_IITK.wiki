                                               **INPUTS for snapping.py**

Path = path to the folder where your images are stored (you can also choose which extension image you want to take)

        thresh_bin=10                   ( granularity of  r_mod )
        range_thresh=0.05            (granularity of angle)

        Extension: the extension of image file you want to include

**Parametres for houghline**
lines = cv.HoughLinesP
(img, r_granularity=0.1,theta_granularity=.001,threshold=10,minLineLength=10,maxLineGap=10)


All points related to an image saved in a json file name **wts.json**

**Format of data in wts.json:**
[ label, x1, x2, y1, y2, default weight_of_line ]




                                               **INPUTS for weightsnew.py**

An input file wts.json from snapping.py

chk= weight threshold for checking if weightvalue is too high 

x=bnd
(i=first_values_from_data
,inc_r=.5,(granularity of r )
thresh_wt=0.3,(threshold for the pixel value)
img=img,
sample=5,(number of samples to be taken on a line)
dis_value=3 (default value for weight if we go beyond the image size)
)

**Format of data in final.json:**
[ label, x1, x2, y1, y2, weight_of_the_line ]





                                          ** INPUTS for check.py**

Input is taken from check_data.json,check1_data.json,check2_data.json which is generated from weightsnew.py

The main idea of this function is to check which points are giving high values for weights


Red dot on image represents  the starting point on line and the blue dot represents the point where it crosses the check value



                                                 **How to run**


Create a folder with some name and extract the zip file there
Create two sub-folder name  **images and json**

Run the file on command line by:
       ** python3 snapping.py **

***all the images related will be in the images folder with their parent name with addition to 1-4 and the related json file will be in json folder with the parent image name.**

**Example:**
If parent image name in abc.png

Images folder will contain abc1,abc2,abc3,abc4
1:proper houghline image with all lines
2:snapped lines overlapped on origInal image
3:lines after snapping on a black background
4:image where points indicate the abrupt weight values
And 
json folder will contain abc.json


**Link To Presentation:**

https://docs.google.com/presentation/d/1_pGzyOEuIIwXD45a5_xnGwjw--Q3n7hBV9wjQxv3-mA/edit?usp=sharing

