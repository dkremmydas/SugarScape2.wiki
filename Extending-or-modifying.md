##Changing an existent rule (movement, consumption, etc.)
Each rule is a class that implements a specific interface. For example rules for moving agents should implement MovementAbility interface (GatheringAbility, ConsumptionAbility, etc.). In order to modify an existent rule, one should write a rule that implements the corresponding interface and then go to parameters.xml of the RunConf and modify the rule class.
An example for the movement rule is provided below:

##Adding behavior to agents or to landscape