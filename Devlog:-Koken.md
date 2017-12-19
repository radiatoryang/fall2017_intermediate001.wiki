# "Post-Mortem"
Final Project Postmortem: at the end of the project, each group member must individually write a 300 word "project post-mortem"... (a) describe the project concept and its scope, (b) describe your contributions to the project, (c) 2 things that went right and why, (d) 2 things that went wrong / what could be improved, and why

* a)
Our Mario 64 Recreation focuses on one level "Whomp's Fortress" and tries to recreate the gameplay of the specific level as well as get in touch with the core features of the original Mario 64 game. For the final version, we successfully created a complete gameplay for the level and create visual and audio elements that generally fit the original version of Mario 64.
* b) 
I was responsible for the character control of Mario. I also modelled piranha plant and animated it, and made the coin collecting sound. Besides, I implemented the Mario animation created by Michael, implemented the piranha behavior created by Nick. I created and kept track of the group GitHub, and handled (one) weird git-problem (fortunately, besides regular yet harmless merging conflicts, we only encountered one serious GitHub problem and eventually fixed it!). 
* c)
1. Overall movement function
I am glad that my movement scrip works well together with particle/sound/animation created by my group members. We are really organized throughout and really utilized GitHub to efficiently work on same script and not mess up with the version. 
2. Mario "Feel"
The Mario feels good because the movement fits well with the animation and together recreate a Mario 64 control. Keep playing Mario 64 on emulator during the dev process really helps us to have a consistent understanding of the movement.
* d) 
1. A more fluent/seamless animation with movement
Sometimes animation and movement are not in the same pace/represent in a different way from original Mario. We didn't have time to tune/rework the animator or create in-between states to connect different animation. The logic of my movement script also makes it difficult to organize animation in an efficient way. I should pay more attention to the structure of my script
2. A more precise level design
We still have some minor level design that are not consistent with the original game. Because we don't necessarily have an opportunity to compare our game to the original game down to the details of jump height, jump distance, etc. I made the variables public, but we haven't got a chance to do precise tuning. The result is ok, but definitely improvable.
# "The Door Problem"

## What's the main point of this post?
The main point of this post is to show us the normal workflow in game development through an analogy of a "door problem". England shows us how this "door" is created from brainstorm and concept to execution and production. Starting from the very first phase in which the door is just a concept, England gives a list of questions to show how a game element is brought up in a typical game design process, including how the game interacts with people, how the game is visually designed, etc. Then, she illustrates how "the door problem" is solved in different departments of a team, gives a glimpse of the different roles in a game design process. England shows, especially for those who are not familiar with game design, how game design is divided into many procedures or even trivial decisions across a large range of positions.  
## Which job sounds the best/worst?
I think Core Engine Programmer sounds the worst in terms of intensity and enjoyment. “I have optimized the code to allow up to 1024 doors in the game.” It seems that this position is all about interacting with code and deal with the code itself instead of being able to change something in the gameplay. Personally, I would prefer Art Designer, who gets the chance to deal with the appearance of the game. It is very straight-forward and intuitive. 
## Did any of the jobs surprise you?
I am surprised by the job of Tool Programmer. It is like a meta position in game design, who design the tools for game design process itself. Since in most cases, we use Engine that are somehow well-designed and I barely think about changing that and make my own one .








# "10 PRINT"
Platform study is to study the relationship between platform and code, how it is performed and executed. 10 is a start line number of Commondore 64 and also the increments of each line so that more lines can be inserted more easily. Random Number Generator of 1 is equal to 0.18556..... RND will always return same value when the parameter is 1, different value based on the seed

# "10 PRINT" 2
Porting is to distribute the code into a new platform. It includes tons of programming to re-create the same feel on another platform. An even better port would also utilize the new platform to the pre-existing code
The one I like the best is the perl port, which creates a more-maze like structure. It looks really interesting and how the code got transformed into something new on another platform. "Brainfuck" i'm dead. All the symbols represent Hello WOrld. SO funny.

# Midterm Game Concept
My game will be about me trying to watch sunset through giant buildings by getting higher and higher. The player will move around and trigger staircases to appear in the game and try to get to a higher place by combination of staircase. It will be difficult to create different modes of puzzle as well as to create variety of puzzles. Also, I am thinking about "staircase" to be the ability of the character, which means characters will be able to perform it whenever they want. But this increases the complexity of the game, so I should figure out how to create-destroy prefabs efficiently and create detection to prevent bugs.

# Midterm Game Devlog
To be honest, I was very desperate in these weeks since I keep coming up with new ideas and figuring out how it cannot work and giving up on the idea. I guess this is a part of the design process. But it feels really good when I finally thought of a workable idea and actually made it in the game. This week, I redesign the core mechanism. The new mechanism allows the player to change the direction of gravity, so the game is now a 3D puzzle solving game. Players now need to utilize the gravity direction to reach different parts of the space to get to the destination.
Problems so Far:
1. Character Movement feels unnatural
2. Smooth Rotate
3. Indicate Gravity Change/ Rain?
4. 

#Midterm Game Devlog Milestone 3
I started modelling the character, I decide to use cloth component to create silhouette and a dark avant garde style. It is going well at this point. I think I still need to tune the control of the game and also add some camera animation for that.

#Midterm Game Devlog Milestone 4
I created the death/restart function, compliacted the level and deepen the visual style. I tuned the control of the character to make it more natural to walk a round the puzzle. I add a new feature which allows the gravity to change several seconds after the button is activated. I think this allows mroe dynamics of the game to rise up.
For me, the happiest moment is to create a beautiful visual style and keep consolidating the style with particles, lighting, etc. 



Prototype
1.
 role, look and feel, implementation,integration
2.
Since the visual communication is considered, it is a look-and-feel prototype.

3.
I think it should be look-and-feel because it represents hwo pizza box works and touches but the utility is not fully made. 