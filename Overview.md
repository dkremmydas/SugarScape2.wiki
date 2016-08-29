##General
A full implementation of the [Growing Artificial Societies](https://mitpress.mit.edu/books/growing-artificial-societies) of Joschua M. Epstein and Robert L. Axtell is attempted. 

In order to do so, we utilize object oriented approach as much as possible in order to progressively build the book's story. Also different *running configurations* (RunConfs) are used to present book's figures and discussion. Each RunConf is a preset run where various options are selected in order to confront to a book subsection discussion.

Within every RunConf, the user can re-define the loading classes, the agent and landscape classes and any corresponding rules. All the above are defined in the configurations/{RunConf}/parameters.xml file.

Currently the following RunConfs are available.

| Run Configuration | Description | Features |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SugarScape2.Ch2-p30 | Chapter 2, pages 21 -30. G and M rule are implemented and the relevant figures of the book are reproduced. Additional rules that more accurately represent the agent's behavior are created (Consumption, Death, Vision rules), altough not explicitly present in the book. | Agents' position on the grid, time series of population, mean agent vision/metabolism |
| SugarScape2.Ch2-p30.Batch | Chapter 2, pages 21 -30. A batch configuration to make different replications for various metabolisms and vision settings and get a text file for further data analysis | Figure II-5 (p.31) is replicated |
| SugarScape2.Ch2-p37 | Chapter 2, pages 32 - 37. The R (replacement) rule is implemented and the wealth distribution of the population is discussed | The real time position of the agents in the grid is augmented with a heatmap color, showing their wealth /  The wealth distribution (Animation II-3) is replicated / The Gini index of the sugar wealth is provided as a time series figure |
| SugarScape2.Ch2-p41 | Chapter 2, pages 37 - 41. The social network of neighbours is discusses | Real time animation of neighbour social networks |
| SugarScape2.Ch2-p42 | Chapter 2, page 42. Agents are arranged in the lower left square of the grid | Animation II-6 is reproduced |
| SugarScape2.Ch2-p44 | Chapter 2, pages 44-45. Seasonality in growback rule is introduced. |  |
| SugarScape2.Ch2-p50 | Chapter 2, pages. 45 – 50. Pollution is introduced. | Rules P, new M and D implemented / A display showing the accumulation of pollution. |
                                                                                       

More on running the model's various RunConfs are given [here](#Instructions-on-running-the-model).

##Code Structure
The important folders are the following:

+ *src* folder contains the java code. The following packages are present: <img width="237" alt="package structure" src="https://cloud.githubusercontent.com/assets/13544631/18036287/0e04eb06-6d6f-11e6-97c4-3c4e6a3708a5.PNG">
+ *configurations* folder that contains information on the various RunConfs. More on the use of that folder can be found [here](https://github.com/dkremmydas/SugarScape2/wiki/Repast-Simphony-Features)

##Instructions on running the model
In order to setup and run the model, please follow the below steps:

1. [Download](http://repast.sourceforge.net/download.php) and install Repast Simphony
2. [Download](https://github.com/dkremmydas/SugarScape2/archive/master.zip) and unzip the repast.simphony.demos.SugarScape2 model
3. Open Repast Simphony and within its eclipse environment do the following
  1. Go to File > Import ..
  2. Select General->Existing Projects into Workspace (go Next)
  3. Go to "Select root directory" textbox and find the folder where you unzipped the SugarScape2 model
  4. The Sugarscape2 project will appear below and you have to select it and press Finish
4. You should see the SugarScape2 project. It is more conenient to open the Java perspective (default is Relogo)
5. On the menu click Run > Run Configurations ...
6. Expand the "Java Application" and you will find the RunConfs of the model
7. To run a RunConf, select it and click the Run button

##Related Projects

+ http://sugarscape.sourceforge.net
+ https://en.wikipedia.org/wiki/Sugarscape