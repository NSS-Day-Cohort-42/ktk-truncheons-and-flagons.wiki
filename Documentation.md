# Custom Event reference 
"startGameButtonClicked"

"AllTeamsSelected"
detail: {
teamIds: [select1.value, select2.value, select3.value]
}

//these int values passed to GameMaster to hold in the "teams: [ ]" array of the "state" object; when GameMaster then renders the current component as ScoreForm(), that function is passed that array of team ids as it's first argument - ScoreForm(state.teams)


"roundSaved"
detail: {
  "scores": [
             {teamId: id, score: 
         
            ]
}


# Naming Conventions
