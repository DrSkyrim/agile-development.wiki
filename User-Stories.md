## User Story 1: 
As a city planner, I want to see the city's available budget and the costs of different buildings and infrastructure so that I can make informed decisions about how to develop the city.
### Conditions of satisfaction
* The player can see the city's current budget.
* The player can see the construction costs of roads, residential buildings, and factories.
* The player can see how much money will remain after a construction project.
* The player can identify which buildings and infrastructure they can afford.
* The game clearly indicates when the player does not have enough money to build something.


## User Story 2
As a city planner, I want to build roads before placing residential buildings, factories, and other buildings so that all buildings can be connected to the city's road network.
### Conditions of satisfaction
* The player can select the road-building option and choose the starting and ending points on the city map.
* The construction cost depends on the road's length, with longer road sections having a lower cost per unit of length.
* The player can see the construction cost before building a road.
* The construction cost is deducted from the city's budget.
* The length of a road determines how many people it can support in terms of traffic capacity.
* The player can see the capacity of a road before constructing it.
* Residential buildings, factories, and other buildings must be connected to a road.
* The player cannot build a road if the city does not have enough money.

One small consideration: if the player must know the available budget before building a road, the budget should already be visible from the beginning of the game. User Story 2 can then expand this feature to show the costs of all available construction options. 



## User Story 3
As a city planner, I want to choose between building a private home, a residential or commercial building, and a factory so that I can develop the city, accommodate people, and generate revenue while ensuring that the road network can support the population.
### Conditions of satisfaction
* The player can choose between three types of construction:
* Residential home: Has a construction cost and generates very little revenue.
* Commercial building: Has a construction cost and can generate revenue or provide accommodation for workers, depending on its type.
* Factory: Has a construction cost and can generate revenue once it becomes operational.
* The player can see the construction cost and the expected revenue or accommodation capacity of a building before placing it.
* Buildings must be connected to the road network.
* Each building that provides accommodation has a defined capacity for residents or workers.
* Constructing a building increases the number of people living or working in the city, as applicable.
* The game checks whether the road network has sufficient capacity before allowing a new building to be constructed.
* The player cannot construct a building if doing so would cause the population using the road network to exceed its capacity.
* Construction costs are deducted from the city's budget, and revenue is added when the relevant building begins generating income.



## User Story 4
As a city planner, I want to see the expected income and expenses of each building over a specific period so that I can understand how construction ### decisions will affect the city's budget and plan for future development.
### Conditions of satisfaction
* The player can see the initial construction cost before placing a building.
* The player can see the expected daily income or expenses associated with each building.
* Residential homes generate expenses, while factories can generate income once they become operational.
* Buildings that accommodate workers can affect the city's population and road capacity.
* The game calculates the total income and expenses at the end of each in-game day, at midnight.
* The player's budget is updated according to the income and expenses calculated for that day.
* The game displays a financial summary showing the starting budget, total income, total expenses, and final budget.
* The player can use this information to decide whether the city can afford further construction.



## User Story 5
As a city planner, I want to view the current and available capacity of buildings, factories, and roads so that I can decide where to expand the city without exceeding housing, employment, or traffic limits.
### Conditions of satisfaction
* When the player selects a residential building, the game displays its total accommodation capacity, the number of residents currently accommodated, and the number of additional residents it can accommodate.
* When the player selects a factory, the game displays its worker capacity, the number of workers currently employed, and the number of additional workers it can accommodate.
* When the player selects a road, the game displays its traffic capacity, its current traffic load, and its remaining capacity.
* The game updates the displayed capacity when residents, workers, or traffic levels change.
* The player can use this information to determine whether additional buildings or population growth can be supported.
* The game warns the player when a building or road is at full capacity or when its capacity has been exceeded.
