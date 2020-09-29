
This is a full implementation of the <a href="https://mitpress.mit.edu/books/growing-artificial-societies" target="_blank">Growing Artificial Societies</a> of Joschua M. Epstein and Robert L. Axtell using <a href="https://repast.github.io/" target="_blank">Repast Simphony</a>. 

Currently chapters 2, 3 and 4 have been fully implemented. For each chapter the rules of the agents and the space are written in a clear object oriented way. The features offered by Repast simphonny framework are also utilized and many graphs of the book are replicated. Extending the model (altering behavior, showing new graphs, etc.) is straightforward.

Our implementation replicates the original properties and rules of the SugarAgents and the SugarSpace (see table below). However we disintegrate further certain rules. For example the original [M]ovement rule is splitted into the Vision, Gather, Move and Death rules.

|Chapter   |Agent Properties   |Original Rules   |Additional Rules   |
|:---:|:---:|---|---|
|2   |Vision, Age, Sugar metabolism, Sugar holding   |*Agents:* [M]ovement<br/><br/>*Space:* [G]rowback, [R]eplacement, [P]ollution formation, Pollution [D]iffusion  |*Agents:* Vision, Death, Gather   |
|3   | Sex, Childbearing age range, Cultural tag  |*Agents:*<br/> [S]ex, [I]nheritance, [C]ultural transmission, [C]ombat   |   |
|4   |Spice metabolism, Spice holding   |*Agents:*<br/> [T]rade   |Welfare estimation   |


<br/>
The implementation also replicates several charts that are found in the book. For this several 'Repast simphony launchers' can be started. In the following table we give their list:



| Launcher | Description | Features | Sample video |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
| p30 | Chapter 2:  G and M rules. <br/> | Charts on Distribution of Sugar Wealth; Evolution og Gini coefficient; Evolution of ean Vision and Metabolism |<a href="https://youtu.be/ipxyEkUDVng" target="blank">https://youtu.be/ipxyEkUDVng</a>
| p37 | Chapter 2: G, M and R | Coloring of agents according to their sugar welath; All charts of p30 | <a href="https://youtu.be/13tvxLi7Ogk" target="blank">https://youtu.be/13tvxLi7Ogk</a>
| p41 | Chapter 2: G, M and R | Animation of neighbours' social networks | <a href="https://youtu.be/JRrJ_UcF5ts" target="blank">https://youtu.be/JRrJ_UcF5ts</a>
| p42 | Chapter 2, page 42. Agents are arranged in the lower left square of the grid | Animation II-6 is reproduced |
| p44 | Chapter 2, pages 44-45. Seasonality in growback rule is introduced. |  |
| p50 | Chapter 2, pages. 45 – 50. Pollution is introduced. | Rules P, new M and D implemented / A display showing the accumulation of pollution. |
                                                                                       

