# Welcome to the MicrobesAndMath_2018 wiki

## Instructors
* Dr. Amy Schmid, Duke University Associate Professor in Biology
* Dr. Cindy Darnell, Postdoctoral Associate
* Angie Vreugdenhil, Research Associate and Lab Manager
* Cullen Roth, PhD Candidate
* Rylee Hackley, PhD Candidate
* Christy Flint, Micro World Investigation Lab Coordinator
* Deb Bailey, Micro World Investigation Lab Co-coordinator

***

## Learning Objectives
### Study of microbial growth can teach about basic biological functions and complex systems
* Microbes can be beneficial, digesting food and aiding the immune system
* Microbes can be harmful, causing infections in humans and the environment
* Microbes can be useful for industry and biotechnology
### Modeling microbial growth teaches basic scientific and mathematical concepts
* Using a pipette
* Spectrophotometry 
* Aseptic technique
* Replication, sampling, and statistics
* Logarithms and regression

***

## Part 1: Introduction
* [Link to introduction slides](https://drive.google.com/file/d/1_0TRtHEm7nph3pRFnMeC8W18iVHW17XZ/view?usp=sharing)

***

## Part 2: _Haloferax_ growth curve

* [Excel data file - will download immediately](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/H_salinarum_growth_curve.xlsx)

### Experimental Design
What variable are we testing? (e.g. genetic? nutrient? stress?)
What kind of conditions and replicates do we need?

Hypothesis:

### Procedure

**Determining the concentrations of the starter cultures**
1. Pipette 1 ml fresh, sterile media into a cuvette (blank)
2. Pipette 900 μl fresh, sterile media into a second cuvette
3. Carefully pipette 100 μl of your grown culture into the cuvette and pipet up and down a few times to mix cells.
4. Repeat steps 2 and 3 for all your biological replicates.
5. Using the spectrophotometer, add your blank cuvette and press “Blank”.
6. Add your first culture cuvette and press “Sample”. Write down the optical density. Repeat for your other cultures (biological replicates).
7. Calculate actual OD of culture by multiplying by original dilution factor.

**Diluting cultures**

We are going to calculate how to get our cultures to specific OD600. The formula to remember is **C1V1=C2V2**. C is concentration (or absorbance, in our case) and V is volume. We want 25 ml of culture with an OD600 of 0.1. How much of our original culture do we want?
Now, subtract this amount from 25 ml to see how much fresh media we should add.

1. Pipette the amount of fresh media into a flask.
2. Pipette the amount of original culture into tube.
3. Mix by shaking gently
4. Add flasks to incubator (shaking, 42°C). Record time.

**Measuring growth**

1. Remove 1 ml from culture and add to cuvette
2. Record OD600 and time.
3. Repeat at least every 2 hours
4. Plot and model! <br />

### Alternative: plating serial dilutions in lieu of optical density
![](https://microbeonline.com/wp-content/uploads/2016/10/Pour-Plate-Technique-Calculation.jpg) <br />

### Example _Halobacterium salinarum_ growth curve
[Excel file will download immediately](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/H_salinarum_growth_curve.xlsx)<br />

I have included the approximate times I took samples on this file to help with planning future experiments. These cells were growing in rich media (see recipe above) at 42 degrees C in a shaking incubator at 225 rpm. <br />
I also took samples for serial dilutions and plating at a subset of timepoints. The bottom graph shows the results of counting single colonies and calculating back to the original culture. Note that the majority of the curve correlates with the OD data, but there is a drop-off in number during stationary; this is likely the difference between biomass (all cells) detected by OD and actively dividing cells detected by plating. <br />
<br />
CFU = colony forming unit

***

## Part 3: Modeling growth

Literature: [Paper on microbial growth modeling](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/Zwittering.pdf)

### Parametric models using Excel
[Notebook - file with download automatically](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/Microbial-Growth-Spreadsheet.xlsx)

### Python download for those interested in coding

For this course, we will be using Jupyter notebooks and a version of python called Anaconda. Luckily Anaconda installs both Jupyter notebooks  and Python as defaults! For running Jupyter notebooks where we will evaluate python code and make figures, we will also need an internet browser such as Google Chrome (as long as it's not Internet Explorer). If needed, please download Google Chrome. 

Download Anaconda [here](https://www.continuum.io/downloads)

For your system (i.e. Windows or Mac OS) download the appropriate version of Anaconda. Click the tab with your system name (the webpage should do this for you). Scroll down the page for a blue button on the right hand side and download the graphical installer of Python 2.7 
After downloading the graphical installer of Python 2.7, run the installer and follow its directions. 
Anaconda (Python 2.7) along with Jupyter notebooks should now be installed on your computer. 

[Intro to Jupyter notebooks guide](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html)<br />

[Intro to Microbial Growth Modeling Jupyter notebook](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/Introduction%20and%20Modeling%20of%20Microbial%20Growth.ipynb)<br />
[Test data in .csv format](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/test-data-noise-curves.csv)



***

## Part 4: Additional experiments

### Measuring migration

Soft agar plates for measuring swimming distance

### Microscopy and cell shape

Slides with halophiles of various shapes
* [ImageJ download](https://imagej.nih.gov/ij/)
* [MicrobeJ download](http://www.microbej.com/download.html)

### Microbial warfare

Plates with antibiotics, stresses, and other halophiles spotted for zones of inhibition

### DIY growth media

Everything you need to make growth medium from the grocery store <br />
[Halophile media recipe - file will download immediately](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/Halophile_recipes.pdf)<br />

[Christy's NCMNS recipe for homemade _Halobacterium salinarum_ medium](https://github.com/CindyDarnell/MicrobesAndMath_2018/raw/master/NCMNS_Activity_Growing%20Microbes.pdf)

***

## Part 5: Conclusions and feedback

### NC public schools scientific literacy goals 
[link](http://www.ncpublicschools.org/curriculum/science/)<br />
* Find or determine answers to questions derived from everyday experiences.
* Describe, explain, and predict natural phenomena.
* Understand articles about science.
* Engage in non-technical conversation about the validity of conclusions.
* Identify scientific issues underlying national and local decisions.
* Pose explanations based on evidence derived from one's own work.

**Science and Engineering Practices**
* Asking questions and defining problems
* Developing and using models
* Planning and carrying out investigations
* Analyzing and interpreting data
* Using mathematics and computational thinking
* Constructing explanations and designing solutions
* Engaging in argument from evidence
* Obtaining, evaluating and communicating information

**Crosscutting Concepts**
* Patterns
* Cause and effect: Mechanism and explanation
* Scale, proportion and quantity
* System and system models
* Energy and Matter: Flows, cycles, and conservation
* Structure and function
* Stability and change

***

## Extras

### Online learning from Genetic Science Learning Center
[learn.genetics.utah.edu](learn.genetics.utah.edu)<br />
[teach.genetics.utah.edu](teach.genetics.utah.edu)

### Online textbooks from OpenStax - search for more subjects!
[Microbiology](https://cnx.org/contents/5CvTdmJL@5.3:rFziotaH@4/Introduction)<br />
[Genetics and Evolution](https://cnx.org/contents/PhcFUBru@2.39:QhGQhr4x@7/Biological-Molecules)

### Teaching Resources for Microbiology
http://microbiologyonline.org/teachers/resources <br />
https://asm.org/index.php/in-the-classroom#teaching

### Teaching Resources for R, statistics <br />
https://swirlstats.com <br />
https://rstudio.com/resources/cheatsheets <br />
https://openstax.com  Great for troubleshooting! <br />
http://www.statisticshowto.com/ <br />
https://www.graphpad.com/quickcalcs/ <br />
https://www.datacamp.com/ <br />

### Data Visualization
https://datavizcatalogue.com/ <br >
https://towardsdatascience.com/big-data-information-visualization-techniques-f29150dea190

### Courses from MIT OPEN Courseware
[Antibiotic resistance](https://ocw.mit.edu/courses/biology/7-345-the-war-on-superbugs-antibiotic-development-and-the-emergence-of-drug-resistant-bacteria-fall-2015/)<br />
[Surviving extreme conditions](https://ocw.mit.edu/courses/biology/7-345-survival-in-extreme-conditions-the-bacterial-stress-response-fall-2010/)<br />
[Virus-Host interactions](https://ocw.mit.edu/courses/biology/7-346-virus-host-interactions-in-infectious-diseases-spring-2013/)

### Resources for laboratory equipment
https://publiclab.org <br />
https://cheapassscience.wordpress.com <br />
https://diybio.org/ <br />

**DIY Incubators:**<br />
https://youtu.be/wTtLA8t4yZ4 <br />
https://youtu.be/9FmUKuFGopg <br />

### Fun stuff
[The scale of the universe](http://htwins.net/scale2/)<br />
[Biology parody songs](https://www.youtube.com/playlist?list=PLrPhCtnQNkWZZofdSPtQBwS-tnAtCjJif)
