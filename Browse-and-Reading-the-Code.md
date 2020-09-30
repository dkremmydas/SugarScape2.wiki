### Packages
There are five packages, each one containing code specific to:

<p>
<img src="https://user-images.githubusercontent.com/13544631/94681540-effce880-0323-11eb-992a-40e93b854028.png" align="right">

1. **agents**, the SugarScape agents
2. **space**, the Sugarscape space
3. **builder**, initiating the simulation (reading parameters from outside, creating and positioning the agents in space, etc.)
4. **datasources**, the reporting and chart components of the model
5. **utlities**, utility functionality
</p>





### SugarAgents

<p>
<img src="https://user-images.githubusercontent.com/13544631/94682967-0b68f300-0326-11eb-93d0-4eb758123c3b.png" align="right">
There is one agent class for each chapter, named as *SugarAgent_chX*. Each chapter's agent class extends the previous chapter's one. Thus *SugarAgent_ch4*, extends the *ugarAgent_ch3* that in turn extends *SugarAgent_ch2*. In this way, all properties found in the initial chapter 2 agent, are also found in the subsequent chapters. For instance, the property *age* is defined in chapter 2, but it is also available to the subsequent chapters through the aforementioned class inheritance.
</p>

<p>
<img src="https://user-images.githubusercontent.com/13544631/94683638-1ec88e00-0327-11eb-8caf-e6465b56e044.png" align="right">
Regarding agent rules, they are defned in the package *agents.rules.\**. They rules are coded as classes implemeting abilities interfaces. For example, the *DefaultCombat* rule is implementing the *CombatAbility* interface.
</p>
