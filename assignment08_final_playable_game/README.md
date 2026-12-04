# Tank Battle: single player game

A one-player version of Tank Battle that runs in your browser with no server and no internet. Open `tank-battle-solo.html` in a modern browser (Chrome, Edge or Firefox) and play.

You drive one tank. Three AI teams play against you. Every team has a depot holding Energy Cells, and the team with the most Cells in its depot wins.

On the Menu pick your team color and name, then choose **ONE MATCH**, **CAMPAIGN** or **PRACTICE** (no clock or score, for learning the controls). This guide covers Match and Campaign.

## The basics (both modes)

- **Your depot** holds your team's Cells. Each depot starts with 20.
- **Raid:** drive into an enemy depot. One Cell moves to your tank every 0.4 seconds. You carry up to 5.
- **Store:** drive into your own depot to add what you carry to it. Only Cells stored in a depot score.
- **Pick up:** drive over a pile of dropped Cells to add them to your load. A tank that is destroyed drops what it carries.
- **Refuel:** drive onto a green refuel station to refill your energy. The same tank must wait 30 seconds before using a station again.
- **Energy:** a tank has 5 energy bars and 3 hits drain one bar, so 15 hits destroy it.
- **Your color's terrain:** each team can also drive on one element, and it is a wall to every other color. Blue drives on water, Red on fire, White on ice and Gray on rock. Driving into your own element hides you from Wreckers.

### Who you are fighting

- **Wreckers** (black tanks) belong to no team and attack anyone they see, including depots. In this game 3 new Wreckers arrive every 15 seconds, with no limit on how many can be alive in Match and Campaign. A destroyed Wrecker is replaced 10 seconds later, on top of the waves.
- **Raiders** (team color) steal Cells from other depots. If a team's whole Raider squad is destroyed, a new squad arrives 60 seconds later.
- **Calling your Raiders home:** press **Q** and your team's Raiders stop raiding and return to defend your depot, keeping any Cells they carry, for 20 seconds. They shoot enemies that come near. Press Q again to renew the call. Other teams' Raiders are not affected. The ping ring also appears at your tank, with a 1 second cooldown between presses.
- **Auxiliaries** (team color) defend their own depot and attack tanks they see.

A depot that Wreckers destroy comes back when a teammate delivers a Cell to it.

### Wrecker waves

| | |
| --- | --- |
| First wave | 15 seconds after the round starts |
| Wave size | 3 new Wreckers, every 15 seconds |
| Waves per round | 20 (the last at 5:00), so 60 Wreckers from the waves alone |
| When you destroy one | A replacement arrives 10 seconds later, on top of the waves |
| How many can be alive | Match and Campaign: no limit. Practice: at most 6. |
| Where they appear | On open ground, normally at least 320 pixels from you (closer only if the map has no room) |
| Speed | Match: 75% of full speed in round 1, then 80%, 85%, 90% and 95% in round 5. Campaign: 75% on level 1 rising to full speed on level 11. Practice: 75%. |
| New round | Every Wrecker is cleared at the start of a round and the waves begin again from 15 seconds |

If you leave Wreckers alone the number on the map keeps growing for the whole round, so clear them when you can and keep moving. Watch for them as black dots on the minimap.

### Your special weapons (Match and Campaign)

Space fires your normal rapid shots. You also have five special weapons, on M, N, B, C and V. A small readout at the bottom of the screen shows all of them.

- **Shockwave (M):** a ring blasts out from your tank. Every Wrecker, and every Auxiliary and Raider of another team, within 10 tiles takes 5 hits' worth of damage. Enemy shells inside the ring are wiped out. Your own team is not hurt. It then recharges for 25 seconds. The readout shows `M - SHOCKWAVE READY` or the seconds left, with a charge bar.
- **Homing missile (N):** a large glowing missile that steers toward the nearest enemy (a Wrecker or an enemy tank) within about 15 tiles of it, and flies about twice as far as an ordinary shot. It deals 5 hits' worth of damage. You get 3 missiles per life, refilled each time you lose a life and at the start of each round. You can launch one every 0.8 seconds. The readout shows `N - MISSILES (n)`. A missile with no enemy in range flies straight, and walls and elements stop it like any shot.
- **Heavy shell (B):** one very large shell that flies straight, like your normal shot but much bigger, and deals 5 hits' worth of damage to whatever it hits. After firing it you reload for 8 seconds, with no limit on how many you fire. The readout shows `B - HEAVY SHELL READY` or the seconds left, with a bar.
- **Mines (C):** lays a mine on the ground just behind your tank. A mine takes 1 second to arm (grey light, then a pulsing red one). When a Wrecker, or an Auxiliary or Raider of another team, comes within about 1 tile of an armed mine, it blows up. Every enemy within 2.5 tiles of the blast takes 5 hits' worth of damage. You get 3 mines per life, refilled each time you lose a life and at the start of each round, and you can lay one every 0.6 seconds. Mines stay on the ground until they go off or the round ends, and your own team never sets them off. The readout shows `C - MINES (n)`.
- **Smoke screen (V):** releases a cloud about 4 tiles wide at your tank that lasts 7 seconds. While you stand inside it, enemies cannot see you: Wreckers lose track of you (as when you hide in your own element) and Auxiliaries and Raiders stop shooting at you. Step out and you can be seen again. It recharges for 20 seconds. The readout shows `V - SMOKE READY` or the seconds left.
- None of the five works in Practice, and none of them hurts your own team.
- Your shield (respawn or shield pack) does not stop you using them.

### Your lives and shield packs (Match and Campaign)

- You have **3 lives**. Each time you are destroyed you lose one life and your tank returns at once at your depot with full energy and no Cells. The round carries on. The top bar shows `LIVES n`.
- After each return you cannot be hurt for 3 seconds. A blue bubble around your tank shows it.
- When your third life is lost the game is over: a defeat in Match, a failed level in Campaign.
- **Shield packs:** 4 glowing cyan packs lie at random spots on the map each round and show as cyan dots on the minimap. Drive onto one for 10 seconds of invulnerability. A chime plays, and the bubble flickers in the last 2 seconds. Picking up another pack restarts the 10 seconds.
- The shield protects your tank. It does not protect your depot.

## Controls

In Match and Campaign the bottom of the screen shows every key as a small box in the `KEY - NAME` style: drive, fire, Q, Tab, Esc and H on top, and under them your five weapons with their charge, for example `M - SHOCKWAVE READY` and `N - MISSILES (3)`. The three weapons that recharge (Shockwave, Heavy shell, smoke) have a charge bar along the bottom of their box.

Press **H** to turn the key boxes off, leaving one small `H - SHOW KEYS` box, and press H again to bring them back. The game remembers your choice in the browser.

| Key | What it does |
| --- | --- |
| W or Up arrow | Drive forward |
| S or Down arrow | Drive backward |
| A or Left arrow | Turn left |
| D or Right arrow | Turn right |
| Space (hold) | Fire along the way your tank faces. Holding repeats the shot every half second. |
| H | Turn the on-screen key boxes off and on (Match and Campaign) |
| Q | Ping, and call your Raiders home to defend the depot for 20 seconds (see Who you are fighting) |
| M | Shockwave (Match and Campaign, see Your special weapons) |
| N | Launch a homing missile (Match and Campaign, see Your special weapons) |
| B | Fire the Heavy shell (Match and Campaign, see Your special weapons) |
| C | Lay a mine (Match and Campaign, see Your special weapons) |
| V | Release a smoke screen (Match and Campaign, see Your special weapons) |
| Tab (hold) | Show the standings board |
| Esc | Open the Leave box (the game pauses). Esc or Backspace there keeps playing. |
| Enter, Space, arrows, Tab, mouse | Move around and press buttons on boxes and result screens |

Steering is tank style: A and D turn the tank, W and S drive it, and the tank speeds up and slows down smoothly.

## One Match

Click **ONE MATCH**. You play 5 rounds against the three AI teams.

1. Each round lasts 5 minutes and is played on a map drawn at random. A map does not repeat within a match.
2. A 10 second break follows each round, with a tally of the round.
3. **Cells and depot damage carry across rounds.** Depots reset only at the start of round 1.
4. After round 5 the team with the most Cells in its depot wins. The result screen says **VICTORY**, **SHARED WIN** (a tie), **DEFEAT** or **NO WINNER**.
5. Wreckers get faster as the match goes on: they move at 75% of full speed in round 1 and 95% in round 5. The waves stay at 3 every 15 seconds in every round.
6. From round 4, an AI team whose Auxiliaries and Raiders are all destroyed is out for the rest of the match. At the end of that round its depot is destroyed and its Cells spill on the ground. If every AI team is out, the match ends early, and you win only if you hold the most Cells or your depot still stands.

You can also lose early: losing your third life ends the match at once as a defeat.

At the end choose **PLAY AGAIN** or **MENU**.

## Campaign

Click **CAMPAIGN**. There are 11 levels, one per map, and each level is a single 5 minute round.

| Level | Map |
| --- | --- |
| 1 | Classic |
| 2 | The Cross |
| 3 | The Donut |
| 4 | The Maze |
| 5 | Archipelago |
| 6 | The X |
| 7 | Four Fortresses |
| 8 | The Diamond |
| 9 | Elemental Heart |
| 10 | Twin Wings |
| 11 | The Hourglass |

- **Level select:** shows each level with its map, locked or unlocked, your best Cells and your stars. The next level to play is highlighted. Your progress is saved in your browser. **Reset progress** asks first and locks the levels again.
- **Difficulty rises each level.** Wreckers get faster, from 75% of full speed on level 1 to full speed on level 11, and each team has more Raiders, from 3 per team on level 1 up to 5 on level 11. The Wrecker waves stay at 3 every 15 seconds on every level.
- **To pass a level,** finish the round with at least as many Cells in your depot as every rival. A tie counts as a pass. Otherwise the level fails and you can **RETRY**.
- **Stars:**
  - 1 star: you pass with a tie.
  - 2 stars: you have strictly the most Cells.
  - 3 stars: you have strictly the most Cells and your depot holds at least 20 at the end.
- Passing a level unlocks the next one. Passing level 11 shows **CAMPAIGN COMPLETE**.
- From level 5 on, an AI team whose Auxiliaries and Raiders are all destroyed is eliminated at the end of the round, and its depot is destroyed. If all three AI teams fall, the level ends at once and you pass.
- Losing your third life fails the level at once.

After a level choose **NEXT LEVEL**, **RETRY**, **LEVEL SELECT** or **MENU**.

## Tips

- Raid in the open only when you can get home. Stored Cells are safe, carried Cells are not.
- Use your color's terrain to escape: other colors cannot follow you onto your element.
- Keep an eye on the minimap for shield packs and for Wrecker dots.
- Refuel before a raid, not after.
- Save the Shockwave (M) for when enemies surround you, aim the missiles (N) at Wreckers that are shooting your depot or at enemy tanks with Cells, use the Heavy shell (B) on a Raider or a Wrecker you have lined up, lay mines (C) in the lanes Wreckers use to reach your depot, and pop smoke (V) when you need to escape or to raid unseen.
- Press Q when your depot is under attack or a rival is closing in: your Raiders come home to defend it. Your own raids lose their help while the call lasts.
- The standings board (hold Tab) shows each team's Cells so you know who to raid.

## Files

- `tank-battle-solo.html`: the whole game in one file. Open it to play.
- `build/`: the build and test scripts. `node single_player_game/build/build.mjs` rebuilds the HTML from the source, and `node single_player_game/build/test-modes.mjs` runs the Match and Campaign checks (run both from the project root).
- `src/`: the game source.
