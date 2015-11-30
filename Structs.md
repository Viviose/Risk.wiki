Within the Risk project, there are several racket structs that help to keep data organized. They are listed here:

## System
The system struct holds information valuable to the program as a whole. The model of the big-bang animation is a system struct, so it is prevalent throughout each aspect of the program. 


| **Component** | **Type** | **Description** | **Default Value** |
|-------------|--------|---------------|-----------------|
| **playerlist** | *List[Player]* | This list represents the players in game, of which there can be 3-6 | `'()` |
| **player-turn** | *Number* | A number 0-5 that describes which player has the turn (0 for Player 1, etc.) | `0` |
| **turn-stage** | *String* | A string describing what part of the turn the games is on ("recruit", "attack", etc.) See list of turns here | ` "init-recruit" `
| **screen** | *String* | A string describing what screen render <LINK TO RENDER> should show | ` "splash" `
| **dicelist** | *List[Dice]* | Contains a list of die for the attack phase | *List[*5 random *Dice*: 2 `defend` and 3 `attack`*]|
| **territory-selected** | *String* | A string that is the same name as the territory it hovers over. It is set "null" if not over an accepted territory | `"null"`|
| **territory-list** | *List[Territory]* | A list of accepted territories in the game | [`INITIAL-TERRITORY-LIST`](https://github.com/Viviose/Risk/blob/master/src/sys-lists.rkt#L77) |
| **debug** | *String* | Just a testing value for devs. Use it for whathaveyou | `LMAOBOX` |
|  **x** | *Number* | The x value for the mouse, should be constantly updated | `0` |
|  **y** | *Number* | The y value for the mouse, should be constantly updated | `0` |
| **card-list** | *List[Card]* | Contains a list of cards and keeps reference of changes to the cards | [`INITIAL-CARD-LIST`](https://github.com/Viviose/Risk/blob/master/src/sys-lists.rkt#L27) |
| **cardsets-redeemed** | *Number* | A number of cardsets that have been turned in on a turn | `0` |
| **territory-attacking** | *String* | A string representing the name of the belligerent territory in an attack | `"null"` |
| **territory-attacked** | *String* | A string representing the name of the victim territory in an attack | `"null"` |
| **armies-attacking** | * *| | `0` |
| **slider-store** | *Slider* | Holds a slider struct that keeps track of the slider's image and army values. | `(create-slider 100 0 0 0)` |