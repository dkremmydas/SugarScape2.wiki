
This is a full implementation of the <a href="https://mitpress.mit.edu/books/growing-artificial-societies" target="_blank">Growing Artificial Societies</a> of Joschua M. Epstein and Robert L. Axtell using <a href="https://repast.github.io/" target="_blank">Repast Simphony</a>. 

Currently chapters 2, 3 and 4 have been fully implemented. For each chapter the rules of the agents and the space are written in a clear object oriented way. Code is easily extendable (altering or writing new behavior, showing new graphs, etc.).

Our implementation replicates the original properties and rules of the SugarAgents and the SugarSpace (see table below). However we have disintegrated  certain rules. For example the original [M]ovement rule is splitted into the Vision, Gather, Move and Death rules. Tha application of rules and properties from chapter to chapter is cumulative. This means that agents of chapter 3 follow also the rules of Chapter 2, etc.

The set of agent properties and rules is given below:

|Chapter   |Agent Properties   |Original Rules   |Additional Rules   |
|:---:|:---:|---|---|
|2   |Vision, Age, Sugar metabolism, Sugar holding   |*Agents:* [M]ovement<br/><br/>*Space:* [G]rowback, [R]eplacement, [P]ollution formation, Pollution [D]iffusion  |*Agents:* [V]ision, [D]eath, [G]ather   |
|3   | Sex, Childbearing age range, Cultural tag  |*Agents:*<br/> [S]ex, [I]nheritance, [K]ultural transmission, [C]ombat   |   |
|4   |Spice metabolism, Spice holding   |*Agents:*<br/> [T]rade   |[W]elfare estimation   |

<br/>
The implementation also replicates several charts that are found in the book. For this several 'Repast simphony launchers' can be started, as follows: <br/>

<img src="https://user-images.githubusercontent.com/13544631/94619160-aa510900-02ac-11eb-8863-54cc4c0aef6b.png" width="250" border="1" style="margin: 1em">


 Here is a list of the available launchers:



| Launcher | Description | Features | Sample video |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
| p30 | Chapter 2:  {G} and {M} rules. <br/> | Charts on Distribution of Sugar Wealth; Evolution og Gini coefficient; Evolution of ean Vision and Metabolism |<a href="https://youtu.be/ipxyEkUDVng" target="blank">https://youtu.be/ipxyEkUDVng</a>
| p37 | Chapter 2: {G} and {M, R} rules | Coloring of agents according to their sugar welath; All charts of p30 | <a href="https://youtu.be/13tvxLi7Ogk" target="blank">https://youtu.be/13tvxLi7Ogk</a>
| p41 | Chapter 2: {G} and {M, R} rules | Animation of neighbours' social networks | <a href="https://youtu.be/JRrJ_UcF5ts" target="blank">https://youtu.be/JRrJ_UcF5ts</a>
| p50 | Chapter 2: {G, P, D} and {M} rules  | Pollution concentration map | <a href="https://youtu.be/fOQxodb1iU0" target="blank">https://youtu.be/fOQxodb1iU0</a>
| p58 | Chapter 3: {G} and {M, S} rules  | Coloring of agents according to their Sex; Evolution of Gini, Mean vision and number of agents; Age distribution | <a href="https://youtu.be/vHbo6DE5Xr0" target="blank">https://youtu.be/vHbo6DE5Xr0</a>
| p68 | Chapter 3: {G} and {M, S, I} rules  | As previously, but Inheritance is enabled | 
| p79 | Chapter 3: {G} and {M, S, K} rules  | Share of cultural groups; coloring of agents based on sex and cultural group |  <a href="https://youtu.be/CDaL78_G5yQ" target="blank">https://youtu.be/CDaL78_G5yQ</a>
| p89 | Chapter 3: {G} and {M, S, K, C} rules  | Spatial distribution of combat; all charts of p79 |  <a href="https://youtu.be/NHH8OByqAvk" target="blank">https://youtu.be/NHH8OByqAvk</a>
| p100 | Chapter 4: {G} and {M, W} rules  | Welfare distribution; Gini evolution; Number of Agents; Evolution of metabolism of sugar and of spice;Spatial display of Sugar and Spice |  <a href="https://youtu.be/t2cTkkbdZ3U" target="blank">https://youtu.be/t2cTkkbdZ3U</a>
| p110 | Chapter 4: {G} and {M, W, T} rules  | Evolution of trade prices; all charts of p100 |  <a href="https://youtu.be/kClyGxqHWug" target="blank">https://youtu.be/kClyGxqHWug</a>


                                                                                       

