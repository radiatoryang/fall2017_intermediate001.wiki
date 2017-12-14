Class Slack: https://fall2017intermediate1.slack.com

TO GET OTHER PEOPLE'S FILES / RESOLVE MERGE CONFLICTS:
1. in GitKraken, right-click your remote ("origin" or "github"?) and click "Fetch [remote]"
2. right-click on the remote master, and select "merge [remote]:master into local-[your-branch]" **(DO NOT CLICK "merge [your branch] into master")**
3. resolve any merge conflicts **(DO NOT CLICK "MARK ALL RESOLVED")**
    - in the GitKraken stage, click on the file conflict to "diff" it
    - you can choose which version of the file to use: the one on your branch, or the one from master
    - when you are done, click the button in the upper-right
	
TO SEND FILES TO EVERYONE ELSE:
1. first, do steps 1-3 above (get master files, resolve merge conflicts) or else your PR might fail
2. commit and push your branch
3. go to github.com and submit a PR
4. ask ppl to review your PR, and eventually approve it

<!--
### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire build subfolder that Unity produces (NOT THE PROJECT FOLDER! the build subfolder should have an index.html file in it)..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on [itch.io](http://itch.io), sign-in to your account and create a new game; select "HTML" format; upload the ZIP file from previous step; change itch.io's frame dimensions to 1000 x 800; click "Save" at bottom
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public" and the copy the URL in your browser's address bar)
-->

# FINAL PROJECT: clone a game
- this project is about studying a game and thinking about how it was made
- you decide project scope; how much of the game to clone?
- you cannot intentionally deviate from the original game design unless you finish early
- all games must use primarily 3D assets; if it was a 2D game, adapt it into a 2.5D game
- each group member must CODE+IMPLEMENT at least 1 "system" and MODEL+TEXTURE at least 1 asset

### FINAL DELIVERABLE due Dec 18
- an itch.io game page with a WebGL embed, 3+ screenshots, and Windows + OSX standalone builds (in .ZIP files)... put a link in the Slack #general channel
- devlog 15: at the end of the project, each group member must individually write a 300 word ["project post-mortem"](https://www.gamasutra.com/features/postmortem/)... (a) describe the project concept and its scope, (b) describe your contributions to the project, (c) 2 things that went right and why, (d) 2 things that went wrong / what could be improved, and why

***

## WEEK 14 HOMEWORK, due Dec 14
- no class on Dec 12 (Tuesday runs on a Monday schedule)
- last class meeting / in-class playtest on Dec 14
- remember: every group member must code+implement 1 "system" and model+texture at least 1 3D asset
- remember: this has to run in WebGL, please do a test build in WebGL

***

## WEEK 13 HOMEWORK, due Dec 5
### iterate on project
- we have 2 weeks of class left in the semester!
### prepare for playtest on Dec 5
### be advised: on Week 15, we only have class on Thursday (Dec 14)

***

## WEEK 12 HOMEWORK, due Nov 28
### update your group's task board, make sure everyone has something to do for next Tuesday
### prepare for playtest on Nov 28

***

## WEEK 11 HOMEWORK, due Nov 21
### continue iterating! next playtest is on november 28
- for Tuesday: build out to WebGL, check for errors... does WebGL break anything?
### each person, write their own DEVLOG 11: 
- how is this project going for you? are you feeling like you want more to do, or do you feel overwhelmed?
- talk about one dev problem that happened, and how you solved it... some tricky code? a broken git thing? how to tune some values? etc
- have you done a code task? what was it? if not, what will it be?
- have you done a Maya task? what was it? if now, what will it be?
### yes, we have class on november 21, you are expected to be here

***
***

## WEEK 10 HOMEWORK, due Nov 14
- update your group's task board, delegate work to everyone
- have the "core loop" of your game functioning!
- aim to playtest in-class, with people outside of your group, on Tuesday

***

## WEEK 9 HOMEWORK, due Nov 7 -- setup your group workspace and do initial prototyping

### 0. DON'T DO ANYTHING ON GITHUB OR IN UNITY YET, UNTIL YOU DO ALL THIS STUFF BELOW...
- we want to talk about how to do all this first
- be patient

### 1. SETUP YOUR GROUP WORKSPACE
- create a Slack channel *on our class Slack* and invite me and TA to it
- the person who is "best at GitHub" (?!) should make a new Unity project and initialize it on GitHub
	1. in Unity, setup some basic subfolders in /Assets/ like /Scenes/, /Scripts/, /Models/, /Prefabs/, /Materials/ ... *make sure you save an empty placeholder scene file inside them, or else Git will ignore them*
	2. in GitKraken, initialize the Unity project as a Git repo with a Unity .gitignore
	3. make the first commit, and push the repo to GitHub
	4. add all group members as "Collaborators" on the GitHub (on the repo page, click "Settings")
	5. ask Robert or the TA to look it over, and make sure it looks ok
	
### 2. PRACTICE THE GITHUB STUFF WE TALKED ABOUT
- when the GitHub repo is setup, each group members should make a branch and push a test commit
	1. in GitKraken, clone the repo (DO NOT "DOWNLOAD .ZIP" FROM GITHUB)
	2. click "Branch" and name your new branch after yourself (e.g. "Robert")
	3. in Unity, open your project, and save a blank scene with a unique name (e.g. "RobertTestScene")
	4. in GitKraken, commit and push your change to your branch on GitHub
- after you push your changes to GitHub, you need to ask for permission to send those changes into master (a pull request)
	1. on GitHub, create a new Pull Request, that compares your branch -> master
	2. give your PR a good description, what does it do?
	3. politely ask your group members to check your Pull Request ("hey Frank, can you look at my PR? thanks")
	4. your group member should look over the file changes and code changes, and then leave a comment ("looks good to me")
	5. when at least 2 people have said yes, then someone else should click "Merge Pull Request"... NEVER MERGE YOUR OWN PULL REQUEST!!!
	6. other people can now merge master into their branch, and get your changes!

### 3. DO PRELIMINARY PLANNING
do this on a whiteboard, take a photo, and post it your Slack channel:
- which level(s) are you doing? find a map of it, or sketch the actual layout of the game world
- list the main game scripts you will need (e.g. a "Monster.cs" script, a "GameManager.cs" script)
- define what each script will be doing ("GameManager.cs keeps track of points, and loads the next level after 60 seconds")
- ask Robert or a TA to look at your planning

### 4. PLAN YOUR SPRINT AND TASK BOARD FOR NEXT WEEK
- your goal for next week: **each of you should prototype one aspect of your game, and be prepared to show progress to your group on Tuesday**
	- examples of role prototypes: level design block-out, gameplay documentation
	- examples of look and feel: input, UI, player movement, core interactions or mechanics?
	- examples of implementation: monster AI, powerup, items, game systems
- on your group's GitHub, setup a Project board with 4 columns: BACKLOG, TO-DO, IN-PROGRESS, and DONE...
	1. as a group, add 5-10 task cards to the BACKLOG column
	2. as a group, decide which tasks are most important, and move some to TO-DO
	3. as a group, assign at least 1 TO-DO task to a person; write their name in it, then move it to "IN-PROGRESS"
	4. when that person is done with the task, they move it to "DONE"

***
***

list of possible games you can try to clone:
- Doom 1 (first person arcade shooter, complex tuning and level design)
- Superhot (balancing game feel, stylized low poly)
- Mario 64 (platforming physics, simple art style)
- Gone Home (AAA art and narrative system, surprisingly complex game feel)
- Star Fox 64 (arcade flight simulator, low poly, needs dialogue system?)
- Overcooked (2 player co-op, complex object handling)
- Mario Kart 64 (2 player, complex track design and driving physics)
- Nidhogg 1 (competitive 2 player, very complex game feel and elaborate levels)
- Warcraft 2 (difficult system architecting, building the game map)
- Pokemon Stadium (2 player, difficult menu UI / architecting)
- OR, if you have a VERY GOOD SUGGESTION, THEN MAYBE??????

![](http://www.vlambeer.com/wp-content/uploads/2013/04/level3.gif)

# WEEK 8 homework, due Oct 31 (Tues)

## DEVLOG 08: read ["What Do Prototypes Prototype?"](https://pdfs.semanticscholar.org/30bc/6125fab9d9b2d5854223aeea7900a218f149.pdf) by Apple, and respond in 50-100 words:
- according to Apple, what are the 4 different kinds of prototypes?
- what type of prototype is example 2, and why?
- what type of prototype is example 10, and why?

## INTRO TO PROC GEN LAB
- go to https://github.com/radiatoryang/nyu_vlambeerLab
- FORK the repo to your account, then CLONE your fork to your laptop (copy the ".git" URL from the green button, and then select "Clone" in GitKraken)
- open the project folder in Unity, open Assets/scripts/Pathmaker.cs, read the instructions
- you will be making something kind of like [what Vlambeer did for "Nuclear Throne"](http://rami-ismail.squarespace.com/blog/2013/04/02/random-level-generation-in-wasteland-kings)
- EXAMPLE FROM PAST SEMESTER: https://rahuljoshi.itch.io/floor-generator?secret=dadn6bQ43QKOu0uNqd101Cayw

***
add links to your WebGL demo + forked GitHub repo below:
***
Oscar: https://fujiwaraphoenix.itch.io/speedgen?secret=UVQMymHiZFDM9rLqCSb7IaPDJg
https://github.com/PKMNB0Y/nyu_vlambeerLab

Hannah: https://hw1435.itch.io/intro-proc-gen-lab?secret=UyVDGwgHJt2qdNOkgC60Zw3eog
https://github.com/Exellanela/nyu_vlambeerLab

Cyrus: https://cmr648.itch.io/level-generator-lab https://github.com/cmr648/nyu_vlambeerLab

Ian: https://ifo208.itch.io/intdev-generation?secret=VbtN1bmhpAHi2nQYUfhOqrbiBU, https://github.com/IanOlet/nyu_vlambeerLab

Ben: https://benfried.itch.io/nyu-procgen-ben
https://github.com/bf1081/nyu_procgen

Kelsey: https://cheneke2425.itch.io/progen?secret=hwmvXv5ABAsUSe8DzzlemSgX9k https://github.com/cheneke2425/nyu_vlambeerLab

Erin: https://eerin.itch.io/cityroadonwater?secret=2BZcLgDQgxUeHtHX33cQ4PWSmAA
https://github.com/ErinQ5/nyu_vlambeerLab

Vera: https://limanisnicket.itch.io/procedural-thingy?secret=S0tPOl19EDEDyImeHX36d8xYiY
https://github.com/LimaniSnicket/nyu_vlambeerLab

Charlie: https://hebitsukaimetal.itch.io/charlie-genlab?secret=5NT8SIh6DThs887d4Sm0xyKfg; https://github.com/SentaiRider97/nyu_vlambeerLab

Nick: https://neon-android.itch.io/a-really-cool-maze-for-really-cool-people
https://github.com/ncarbonara/nyu_vlambeerLab

Caitlin: https://cat-efalls.itch.io/spoopy-halloween-tile-generator
https://github.com/cat-efalls/nyu_vlambeerLab

Michael: https://michaelmg.itch.io/forestgenerator
https://github.com/mmg551/nyu_vlambeerLab

Koken:
https://github.com/Kokenishii/nyu_vlambeerLab https://koken.itch.io/progen1

Jay:
https://github.com/Jayliu227/nyu_vlambeerLab
https://jayliu.itch.io/intermediate-proceduralgenerationmap?secret=9DIOEtf05qOypHebZeGQJwqJuBQ

Chit:
https://chit.itch.io/procgen
https://github.com/clt381/ProcGen.git

Keanan:
https://kcp320.itch.io/puccigen
https://github.com/pucci24/nyu_vlambeerLab
***

## MIDTERM PROJECT: autobiographical game
- choose a memory, or moment, or aspect of your life
- keep it small (you only have 3-4 weeks to do this)
- keep it short (1-4 minutes long)
- must be 3D, must be "character based" (we control a character in a game world)
- you need 1 interaction / mechanic other than basic movement (e.g. jump, pick-up, vomit, sing, dance, etc.)
- you must model at least one of each in Maya:
	- a character
	- gameplay object / powerup / pickup / item
	- world object / decoration
- TERRAIN TOOL IS BANNED, UNITY STANDARD ASSETS ARE BANNED
- due October 24th (that may sound like a long time but it's not)

***
HOMEWORK GOES BELOW HERE
***

# WEEK 7, MIDTERM RELEASE, due 10/24
- keep your Github repo updated!!!

- "finish" and release your midterm! (it won't feel perfect, it won't feel 100% finished... release it anyway)
	- you must submit BEFORE the timer ends, via https://itch.io/jam/nyu-fall2017-midterm
	
- release your game: send your game to at least 1 person who does not live in NYC
	- send a private link to friends or family? post a public link on your social media?
	- either way, get some kind of comment / reaction / feedback from the player

***
***

# WEEK 6, MIDTERM MILESTONE 3, due 10/17

- make sure your game is REALLY playable, make sure it ends somehow / has outcomes

- begin art passing: (at least model in Maya, but ideally start painting it too)
	- a character
	- a gameplay object / powerup / pickup
	- a environment / world object

- we'll start playtesting with peers! export to WebGL!! keep updating your github repo

- DEVLOG 06:
	- generally, how is this project going for you? good or bad? why?
	- what are your current problems? what tasks do you have left to do?
	- name 1 thing that felt OK / good / satisfying / or surprising while making your game? 

***
add links to your Milestone 3 WebGL player below here:

Charlie: https://hebitsukaimetal.itch.io/bentleys-bizarre-poop-adventure?secret=GdPJyrhJP0f6azPqtYpEsk0nUmM ; https://github.com/SentaiRider97/Bentleys-Bizarre-Adventure 

Cyrus: https://cmr648.itch.io/midterm-third-turn-in https://github.com/cmr648/IntermediateGameDev_Midterm

Ian: https://ifo208.itch.io/int-dev-midterm-milestone-3?secret=ljbuRawZOuNT4HUABFlyYpjoM, https://github.com/IanOlet/IntDevMidterm

Vera: https://limanisnicket.itch.io/midterm-week-3
https://github.com/LimaniSnicket/Midterm_vl979

Hannah: https://hw1435.itch.io/midterm-milestone-3?secret=bs7qTRTPEVzmhXbAiwB7sXBI5I
https://github.com/Exellanela/InterGDMidterm

Oscar: https://fujiwaraphoenix.itch.io/midterm?secret=Od5m7anEiPQxmcq3KZw2YCeARn8
https://github.com/PKMNB0Y/Midterm

Keanan: https://kcp320.itch.io/ballet-prototype-playtest
https://github.com/pucci24/IntGameDevMidterm

Nick: https://neon-android.itch.io/autobio-milestone-2
https://github.com/ncarbonara/InterDev-Midterm-Game

Kelsey: https://cheneke2425.itch.io/milestone-3?secret=TlXOlA9uPcElleAs3VRaJ9AJE1c
https://github.com/cheneke2425/MidtermProject

Michael: https://michaelmg.itch.io/midterm-v3
https://github.com/mmg551/IntermediateGameDevMidterm

Koken: https://koken.itch.io/midterm 
https://github.com/Kokenishii/GameDev2017_Midterm

Jay: https://github.com/Jayliu227/FindNoWay2Go

Erin: https://eerin.itch.io/midterm-v3?secret=ehnhFYgc5rExFQEQkc2Pb5QW0
https://github.com/ErinQ5/MidtermPorject/tree/RealProject

Caitlin (sorry i kept forgetting to post the links): https://cat-efalls.itch.io/real-midterm-milestone-3
https://github.com/cat-efalls/midterm-cooking

Chit: https://chit.itch.io/catapultautobiotest
https://github.com/clt381/CatapultPrototype

**









# WEEK 5, MIDTERM MILESTONE 2, due 10/10

- start filling out your game world / do some simple graybox level design (see: [#Blocktober on Twitter](https://twitter.com/search?q=%23Blocktober) )

- add an ending or outcome to your game -- it should be possible to win / lose / complete / end your game

- start art-passing gameplay critical objects in Maya (we will learn 3D painting next week)... if your game is about collecting hot dogs, you should maybe model a hot dog, etc.

- DEVLOG 05: how is your project going? (50-100 words)
	- what design or technical problems are you encountering?
	- are you changing the game design at all? are you making this game's scope smaller or bigger? how? why?
	- which tasks are you ENJOYING while making this game? remember this is supposed to be fun!!

***
link to WebGL player + updated GitHub repo below here:
***
Vera: https://limanisnicket.itch.io/midterm-week-2-electric-bugaloo
https://github.com/LimaniSnicket/Midterm_vl979

Cyrus: https://cmr648.itch.io/midterm-second-turn-in https://github.com/cmr648/IntermediateGameDev_Midterm

Nick: https://neon-android.itch.io/autobio-milestone-2  
https://github.com/ncarbonara/InterDev-Midterm-Game

Oscar: https://fujiwaraphoenix.itch.io/midterm?secret=Od5m7anEiPQxmcq3KZw2YCeARn8
https://github.com/PKMNB0Y/Midterm
(I'm actually just uploading everything on the same file)
Koken: https://koken.itch.io/midterm    https://github.com/Kokenishii/GameDev2017_Midterm

Ian: https://ifo208.itch.io/int-dev-midterm-milestone-2?secret=tpBByl4jMqGqlxnq6U9aYpJOY, https://github.com/IanOlet/IntDevMidterm

Keanan:
https://kcp320.itch.io/ballet-class-prototype-week-2
https://github.com/pucci24/IntGameDevMidterm

Kelsey:https://cheneke2425.itch.io/midterm-milestone-2?secret=mNO4efbnQZ0Q1XOInImZXvH3Dhw
https://github.com/cheneke2425/MidtermProject

Michael: https://michaelmg.itch.io/intermediategamedevv2
https://github.com/mmg551/IntermediateGameDevMidterm

Jay: https://github.com/Jayliu227/FindNoWay2Go
https://jayliu.itch.io/intermediate-midterm-week2?secret=m87bu5hqmH6uSPLyFei47XxE0

Ben: https://itch.io/game/edit/183027
https://github.com/bf1081/IntermediateGameDevMidterm.git

Charlie: https://hebitsukaimetal.itch.io/bentleys-bizarre-poop-adventure?secret=GdPJyrhJP0f6azPqtYpEsk0nUmM, https://github.com/SentaiRider97/Bentleys-Bizarre-Adventure ***

Erin： https://github.com/ErinQ5/MidtermPorject

Caitlin: https://cat-efalls.itch.io/midterm-cooking-milestone-2?secret=WOI5uXBmP35gQuKlewBDYyu3C0w
https://github.com/cat-efalls/midterm-cooking

Hannah: https://hw1435.itch.io/midterm-milestone-2?secret=SNGziwKDwiyhWDParEOHkKV2i8Q
https://github.com/Exellanela/InterGDMidterm

Chit: https://chit.itch.io/catapultautobiotest
https://github.com/clt381/CatapultPrototype


# WEEK 4 HOMEWORK: MIDTERM MILESTONE 1, due October 3
- devlog 04: write 50-100 words and plan your game:
	- what is your game concept?
	- what will happen in it? how big is your game world?
	- what do you think will be hard to do? what development difficulties do you foresee with this game concept? what do you need to learn to do?
- upload a WebGL prototype of: basic movement and core mechanic working, in a basic test level, it's OK if everything is gray boxes for now
- upload your project folder to GitHub

***
link to a WebGL player + GitHub repo below
***

Ian: https://ifo208.itch.io/int-dev-midterm-prototype?secret=zvgubVuP4TLuAwxB4T3BEpfWBc, https://github.com/IanOlet/IntDevMidterm

Cyrus: https://github.com/cmr648/IntermediateGameDev_Midterm
https://cmr648.itch.io/midterm-first-turn-in-102

Hannah: https://hw1435.itch.io/midterm-milestone1?secret=eihupU22dfd20zSPpijBmBwhpTk
https://github.com/Exellanela/InterGDMidterm

Oscar: https://fujiwaraphoenix.itch.io/midterm?secret=Od5m7anEiPQxmcq3KZw2YCeARn8
https://github.com/PKMNB0Y/Midterm
 
Erin: https://eerin.itch.io/gamedev-midterm1?secret=cOutQdGffSafjCsRpajwmH9nIOg
https://github.com/ErinQ5/MidtermPorject

Kelsey: https://cheneke2425.itch.io/midtermgameprototype?secret=T6Kt7uCtHd1AMAdXx2LrieWH3Ik
https://github.com/cheneke2425/MidtermProject

Keanan: https://kcp320.itch.io/ballet-class-prototype
https://github.com/pucci24/IntGameDevMidterm

Caitlin: https://cat-efalls.itch.io/midterm-cooking-game?secret=80am80aNczfPtP9Sbg1b7hPFg
https://github.com/cat-efalls/midterm-cooking

Jay: https://github.com/Jayliu227/FindNoWay2Go
https://jayliu.itch.io/intermediate-game-dev-midterm?secret=3Nrv4yrkduoAos5dallgc5lMFc

Vera: https://limanisnicket.itch.io/midterm
https://github.com/LimaniSnicket/Midterm_vl979

Koken: https://koken.itch.io/midterm https://github.com/Kokenishii/GameDev2017_Midterm

Michael: https://michaelmg.itch.io/midterm-v1  https://github.com/mmg551/IntermediateGameDevMidterm

Chit: https://chit.itch.io/catapultautobiotest
https://github.com/clt381/CatapultPrototype

Ben: https://benfried.itch.io/midterm-first-pass-assignment

Charlie: https://hebitsukaimetal.itch.io/bentleys-bizarre-poop-adventure?secret=GdPJyrhJP0f6azPqtYpEsk0nUmM, https://github.com/SentaiRider97/Bentleys-Bizarre-Adventure

Nick: GitHub: https://github.com/ncarbonara/InterDev-Midterm-Game
(Unity is still having trouble building the game)
***

# WEEK 3 HOMEWORK, due Sept 26

## DEVLOG 03: read 10PRINT ch. 25 "Ports" and respond
- what is a "port" in game development, and what makes a "good port"?
- which of the 10PRINT ports do you like or dislike the most? what does the book say about it? do you agree?
- look at this [list of esoteric programming languages](https://en.wikipedia.org/wiki/Esoteric_programming_language)... which is most interesting to you, and why?

## CODE HANDOUT 2: complete the "if statements" page, and we'll go over it next week

## DEVELOP: a Rube Goldberg machine + upload project folder to GitHub
- 7+ phases (i.e. 7 dominos = 1 phase)
- model at least 4 things in Maya, and use Mesh Colliders on them (e.g. model a funnel, or a pipe, or a curved ramp, etc)
- include school-appropriate background music (but OK GO music is banned)
- no default Unity colors (no white cubes plz) and no default Unity skybox
- write some code to let the player start it by pressing SPACE (e.g. press space to open a door, that lets a ball drop down...)
- have some kind of "finale" / "finish" using physics triggers to detect when something falls into place, (e.g. ball falls into a basket and makes the text "THE END" appear...) [video tutorial on triggers](https://unity3d.com/learn/tutorials/topics/physics/colliders-triggers)
- use a sequence of cameras, and use code to move the Main Camera to a specific point... review the code from lecture
- upload your project folder to GitHub... guide: https://github.com/radiatoryang/fall2017_intermediate001/wiki/GUIDE:-basic-GitKraken---GitHub---Unity
- an example from a previous year: https://rahuljoshi.itch.io/rube-goldberg?secret=vU4FXNUHOUihZR0fQQm5tJMGc

***
add links to your WebGL player + GitHub repo below!
***

Cyrus: https://cmr648.itch.io/rube-goldberg-assignment-926?secret=iRpWOoVjVoBTIJ52xIpsJmTnk https://github.com/cmr648/Rube_Goldberg_Rosenberg

Ian: https://ifo208.itch.io/dev-rube-goldberg-pro?secret=PL7m2xhyJ2CAB8HtMbf0NhKm2TQ
https://github.com/IanOlet/RubeGoldbergProject
   
Jay: https://jayliu.itch.io/intermediate-gamedev-week3?secret=JsLr9UTvAAZpiWbyuaWQeEM0nA
https://github.com/Jayliu227/Intermediate-to-GameDev-week3

Oscar: https://fujiwaraphoenix.itch.io/wk3-machine?secret=2HNWdpsHOtAAuJrFuubMakAxdu4
https://github.com/PKMNB0Y/Wk3-Rube-Goldberg

Erin: https://eerin.itch.io/gamedev-rube-goldberg-machine?secret=19ZVcscVrySZJn6xEgZbX9Khhpo     
https://github.com/ErinQ5/Gamedev_HW3

Vera: https://limanisnicket.itch.io/hw3-goldberg
https://github.com/LimaniSnicket/Int.Game.Dev

Charlie: https://hebitsukaimetal.itch.io/into-the-abyss?secret=7cFrAG8wlEkIZWiUZP7Jkn6w
https://github.com/SentaiRider97/Into-the-Abyss-

Nick: https://neon-android.itch.io/down-and-out  
https://github.com/ncarbonara/Rube-Goldberg-Machine

Keanan: https://kcp320.itch.io/goldberg-vending-inc
https://github.com/pucci24/RubeGoldberg

Hannah: https://hw1435.itch.io/rube-goldberg-machine?secret=vt8Bz97bpkHImeQEZTuajxLyrE
https://github.com/Exellanela/RubeGoldberg

Kelsey: https://cheneke2425.itch.io/rubegoldberg?secret=LEB54I6NXzivEK2wd3x1NJRs
https://github.com/cheneke2425/RubeGoldberg

Koken: https://koken.itch.io/wk3 https://github.com/Kokenishii/WK3_HW_Physics

Michael:(press space to start) https://michaelmg.itch.io/rubegoldbergthingy
https://github.com/mmg551/week3HW

Chit: https://chit.itch.io/rubegoldberg
https://github.com/clt381/Rube-Goldberg-Machine
***
***

# WEEK 2 HOMEWORK, due Sept 19

## devlog 02: read 10PRINT ch. 10 "Introduction" (free PDF available at: http://10print.org/)
- write 50-100 words in response to:
- (1) what the heck is "platform studies"?
- (2) in the 10PRINT code, what does the "10" do?
- (3) in the 10PRINT code, what does the "1" in "RND(1)" do?

## complete the vector math handout and we'll go over it in class on Tuesday

## develop: a small 2-3 minute "treasure hunt" game prototype
- short game about exploring a space, finding 4 landmarks / clues, culminating in a "treasure" or goal
- camera perspective can be 2.5D "top down" / or a "third person" mode, up to you? also, you can write camera code, OR you can just parent the camera to your player object, it's up to you

#### 1. prototype the world in the Unity editor
add a big floor plane; roughly place landmarks / obstacles / game objects, for now just use cubes as placeholders for all this

#### 2. prototype a capsule player controller
make a player object that we can control with WASD and/or Arrow Keys.... you choose the complexity:

**OPTION A: if you don't need collision in your game,** you can reuse the simple CubeMove.cs controller we made in class

**OPTION B: if you want collision detection,** you will have to use [CharacterController](https://docs.unity3d.com/Manual/class-CharacterController.html) (specifically, [CharacterController.Move()](https://docs.unity3d.com/ScriptReference/CharacterController.Move.html) )... try translating the pseudo-code below into C#:

    // put this script on a capsule with a CharacterController component on it
    // also: make sure to parent the Main Camera to the capsule, behind it (third-person game) or above it? (top-down 2.5D game)

    // make sure you assign this reference in the inspector
    declare a public variable of type CharacterController called "cc"

    UPDATE:
	// TODO: make sure to multiply directions and values with speed values
	// TODO: make sure to make each value FRAMERATE-INDEPENDENT

	if player holds W, call cc.Move( this transform's forward direction )
	if player holds S, call cc.Move( this transform's negative forward direction )
	if player holds A, rotate this transform to the left
	if player holds D, rotate this transform to the right

	// TODO: I wouldn't bother with jumping, but if you have to, look on the CharacterController.Move() manual page for more on that

      // apply gravity
      call cc.Move( downwards )
#### 3. write a hint script
hint system that measures the player distance or position, and offers appropriate on-screen text clues, for example:

     if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { 
             uiText.text = "go West until the palm tree!"; 
     } else if ( player.position.z < -30f ) { 
             uiText.text = "you went too far south!"; 
     }
#### 4. write a treasure script
lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure

if you need to review how to use Text UI in Unity, [here's a video tutorial](https://www.youtube.com/watch?v=wlY5sRewfVQ) (or, you can parent a 3D Text Mesh to your camera, and that's kind of the same thing)
#### 5. art pass your prototype
when you are done prototyping with cubes/spheres, do an "art pass" and spend 1-2 hours in Maya to model some assets:
- player model (could be a pirate ship? a person hunting for treasure? a UFO looking for cows to abduct?)
- 4+ unique landmark models (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself in Maya)
- the treasure object
- NOTE: when you replace art assets in-game, just parent the Maya models to your prototype objects, and turn off the placeholder renderer... e.g. if you had a capsule character controller, then just parent your new Maya model onto the player object, then turn off the capsule's mesh renderer... there, done! **do NOT remake the entire object from scratch!**
#### examples from previous semesters: 
[Mid-Life Crisis](https://mguimaraes42.itch.io/treasure-hunt?secret=dN2RrBArpjNjIxgNv2qdaI6gUA) | [Martian Treasure Hunt](https://katesmith.itch.io/martian-treasure-hunt)

***
add links to your treasure hunt WebGL players below here
***
Ian: https://ifo208.itch.io/the-grand-treasure-hunt?secret=Z5y5m1rRz8pzKkU5CfQnFgkMVEM

Kelsey: https://cheneke2425.itch.io/youhavemadeyourescape?secret=QMnrlPNiTXqVCWGUFOv5feqjkw

Oscar: https://fujiwaraphoenix.itch.io/wk2-hunt?secret=0E3gFAJh1i0L5GKYVgtCjGRuI

Erin : https://eerin.itch.io/game-dev-treasurehunt?secret=R08f2P35lgZMsKMZGWkfWYoXXMg

Cyrus: https://cmr648.itch.io/treasure-hunt-assignment-918?secret=YiRmLXKaXvmkr4ZtQmaAxcuYNg

Jay: https://jayliu.itch.io/intermediate-dev-treasurehunt?secret=vvYOcDzazUYnTOl1gC5nCl8kN8

Keanan: https://kcp320.itch.io/hot-diggity-dog

Caitlin: https://cat-efalls.itch.io/its-a-gay-adventure

Charlie: https://hebitsukaimetal.itch.io/basically-the-plot-of-naruto-shippuden?secret=M4A1Yj5CTx4aZUdXJKeGVIwrz0g

Michael: https://michaelmg.itch.io/super-guy-bomb-diffusing-adventures

Ben: https://benfried.itch.io/treasure-hunt-assignment

Koken: https://koken.itch.io/treasure

Hannah: https://hw1435.itch.io/treasure-hunt-but-its-bombs?secret=lWEGfF3mVwdsALon7DcHRPZqUBs

Vera: https://limanisnicket.itch.io/bribe-your-dog

Chit: https://chit.itch.io/roman-fort

Nick: (Build problem fixed, thanks Hang!) https://neon-android.itch.io/blizzard-seeker

***
***

# WEEK 1 HOMEWORK, due Sept 12
### PREP: download and install Maya 2018 [free student edition](https://www.autodesk.com/education/free-software/maya) before class on Tuesday
### HANDOUT: complete Intro to Code handouts 2 and 3
- we will go over this next week in-class, but it is NOT for a grade... it is to review code + gauge your comfort level with code
- you can do this with a classmate, but make sure you understand each other's answers, don't just copy responses
### DEVLOG 01: read ["the door problem"](http://www.lizengland.com/blog/2014/04/the-door-problem/) and write 100+ words on [your devlog page](https://github.com/radiatoryang/fall2017_intermediate001/wiki#how-to-make-your-devlog-page) and answer these questions:
1. what's the main point of this post? 
2. which job sounds the best/worst? 
3. did any of the jobs surprise you?
### IN UNITY: re-create any place in NYC with a door (your apartment, including the door? the front of the Empire State Building? etc) using 3D primitives 
- place at least ~150 objects (cubes, cylinders, spheres, etc.) AND/OR spend at least 2-3 hours on building the scene (hint: remember to use Ctrl+D / Cmd+D to Duplicate objects!)
- add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
- make a custom "procedural skybox" [watch the 1st part of the video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- add custom music (school-appropriate) [video tutorial HERE](https://www.youtube.com/watch?v=OvM5kW8PdGo)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- add a text label (what is this place?) using 3D Text / "Text Mesh"
- static camera ONLY! no player controllers or input allowed!
- build out to WebGL, upload to itch.io
- examples: https://je1067.itch.io/apartment-exercise / https://beckett-m.itch.io/nyc-location

***
paste links to your WebGL player on itch.io below here!
***

- (just write your name, and paste the itch URL... e.g.) Robert: https://radiatoryang.itch.io/shapeshit

Ian: https://ifo208.itch.io/int-dev-project-1?secret=2I9wyXpccR3WSKyzR0ARxZgaDw0

Jay: https://jayliu.itch.io/intermediate-week1-dynamictower?secret=QpPuW9e6HZIHD8fFbev009xFq1w

Oscar: https://fujiwaraphoenix.itch.io/intermediate-game-dev-wk1-location?secret=bh7kdrsutWQVCG0I528E1qr54

Cyrus: https://cmr648.itch.io/flatiron-assignment-910?secret=2wuUOZYCfmx4vZVUQ8B6ogmpAcw

Hannah: https://hw1435.itch.io/university-hall

Michael: https://michaelmg.itch.io/my-room

Erin: https://eerin.itch.io/game-dev-1?secret=MRe5fVd2NX2pGd8uDYpBFCKHqZg

Chit: https://chit.itch.io/myroom

Keanan: https://kcp320.itch.io/little-italys-duomo

Koken: https://koken.itch.io/nyc-spot

Kelsey: https://cheneke2425.itch.io/dormroom?secret=2ty5moT7ESCXTrZj8dG33FEajuo

Ben: https://benfried.itch.io/cotton-club-assignment

Caitlin: https://cat-efalls.itch.io/come-back-with-a-warrant

Charlie:https://hebitsukaimetal.itch.io/my-room?secret=Wz7n4EcxNckbmy3g6HRR6pz2pfo

Vera: https://limanisnicket.itch.io/game-dev-hw-1

Nick: (Sorry, I put this link on my own page last night by mistake!): https://neon-android.itch.io/my-apartment