##Changing an existent rule (movement, consumption, etc.)
Each rule is a class that implements a specific interface. For example rules for moving agents should implement MovementAbility interface (GatheringAbility, ConsumptionAbility, etc.). See the rules folders in the {.agents, .landscape} packages: 

<img width="154" alt="rules packages" src="https://cloud.githubusercontent.com/assets/13544631/18036398/0a3d0b04-6d72-11e6-9cd9-472511c00fbc.PNG">


In order to modify an existent rule, one should write a rule that implements the corresponding interface and then go to parameters.xml of the RunConf and modify the rule class.
An example of a movement rule modification is provided below:
<img width="601" alt="modify movement rule" src="https://cloud.githubusercontent.com/assets/13544631/18036436/d1df6346-6d72-11e6-869e-e7c96e86c738.PNG">

##Adding behavior to agents or to landscape
[TODO]


##Writing a custom landscape loader
[TODO]