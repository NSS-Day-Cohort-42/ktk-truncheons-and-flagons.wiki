Welcome to the ktk-truncheons-and-flagons wiki!

Wireframe flow for clicking the "START GAME" button:

![](https://raw.githubusercontent.com/NSS-Day-Cohort-42/ktk-truncheons-and-flagons/master/images/mockups/start-game-flow.png)

Wireframe flow for clicking the "GAME SETUP" button:

![](https://raw.githubusercontent.com/NSS-Day-Cohort-42/ktk-truncheons-and-flagons/master/images/mockups/setup-game-flow.png)

Dependency graph:

![](https://raw.githubusercontent.com/NSS-Day-Cohort-42/ktk-truncheons-and-flagons/master/images/mockups/dependencies.png)

Data Structures:

team:
*  id: Number,
*  teamName: String,
*  dateCreated: Date

player:
*  id: Number,
*  firstName: String,
*  lastName: String,
*  country: String,
*  team: <Reference to team.id>

score: 
*  id: Number,
*  team: <Reference to team.id>,
*  date: Date,
*  points: Number
