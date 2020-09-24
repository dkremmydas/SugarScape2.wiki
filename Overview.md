## Introduction
This is a full implementation of the <a href="https://mitpress.mit.edu/books/growing-artificial-societies" target="_blank">Growing Artificial Societies</a> of Joschua M. Epstein and Robert L. Axtell using <a href="https://repast.github.io/" target="_blank">Repast Simphony</a>. 

Currently chapters 2, 3 and 4 have been fully implemented. For each chapter the rules of the 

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
                                                                                       


##Related Projects

+ http://sugarscape.sourceforge.net
+ https://en.wikipedia.org/wiki/Sugarscape