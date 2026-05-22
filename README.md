🏈 NFL Play Prediction — Tampa Bay Buccaneers

Predicting whether the Buccaneers will run or pass on a given play
using historical NFL play-by-play data.


 🎯 Overview
Binary classification model (run = 0, pass = 1) trained on
Bucs offensive plays from 2020-2022, validated on 2023,
and tested on 2024. Season-based split ensures no data leakage.


 📊 Dataset
- Source: nflverse play-by-play data via nflreadpy
- Filtered to Tampa Bay Buccaneers offensive plays only
- Run and pass plays only (no punts, kickoffs, penalties)



⚙️ Features
| Feature | Description |
|---|---|
| down | Current down (1-4) |
| ydstogo | Yards needed for first down |
| yardline_100 | Distance from opponent end zone |
| score_differential | Score margin at time of play |
| game_seconds_remaining | Time left in game |
| shotgun | Shotgun formation (0/1) |
| no_huddle | No huddle offense (0/1) |


 🔀 Split
| Set | Seasons | Plays       |
|---  |---      |---          |
| 🏋️ Train | 2020-2022 | 4375 |
| 📋 Validation | 2023 | 1382 |
| 🧪 Test | 2024 | 1306 |


 🛠️ Stack
Python, NumPy, pandas, nflreadpy, matplotlib


 🚧 Status
Data pipeline complete. Neural network implementation in progress.
