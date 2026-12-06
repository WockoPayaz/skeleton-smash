<h1>Skeleton Smash | Ghostship</h1>

<h2>How the game works:</h2>
<p>Skeletons randomly appear out of tombs, click on them to capture them before the time runs out.
Each level the number of skeletons to catch to succesfully complete the level increases while the speed of skeletons also increases, making it harder to catch them
Each normal skeleton gives 1 point and a special **gold skeleton** with smaller spawn chance gives 5 points</p>

<h2>Code Breakdown</h2>
<p>Global variables in the start that store game states, score, level, timers and sound effects
setup(): creates the canvas and generates randomly positioned stars
draw(): renders th graveyard, manages skeleton spawning, countdown, score and game screens.
drawSkele(): draws the skeletons duh
drawTomb(): draws gravestones.
startLevel(): Resets score, timer and skeleton spawning for each level.
skeleUp(): Animates skeletons rising from behind tombs
mousePressed(): Handles player clicks, skeleton detection, scoring, level, progression and game restarts
Audio plays from files when u click on a skeleton/pass a level/fail a level.</p>


