Devlog Week1

1.what's the main point of this post?

It is trying to break down this vague impression of game design. Using simple and practical elements(examples):The Door, to show a better way of understanding what does game design do and what does it consist. In addition, this article also using The Door Problem as an example to break down the basic jobs within a big game company. The jobs divided into very detailed and practical way, especially comparing to the impression of game design.
  
2.which job sounds the best/worst?

I think the QA Tester job sounds kind of terrible. It seems like all the fun of playing the game would mostly go away after testing every single matters. Especially the tester has to test each one of them repeatedly and with every actions they can think of to make sure things like: "if a player did this, there won't be a bug. " This job definitely seems a challenge when the tester is not suppose to enjoy a game but finding bugs desperately throughout the play testing section. 

3.did any of the jobs surprise you?

The Monetization Designer job does surprised me a little. Since I never thought there would be a separated job to focusing on this part of game development process.


Devlog Week2

(1) what the heck is "platform studies"?

Platform studies seems talk about the computer code not only itself, but its approach as a cultural text. Which would reflect history and its social contents. Focusing on the lower computational levels.

(2) in the 10PRINT code, what does the "10" do?

"10" is line numbers. It is a easier way to add additional lines. The lines
after this will not have to be renumbered or referenced again. 

(3) in the 10PRINT code, what does the "1" in "RND(1)" do?

"RND" is the random function, and the 1 in it is the random seed, which defines this function for generates random numbers between 1 and 0.


Devlog Week3

1. Port is a development which built in one of the platforms. It is to build a port that would not only work for this only system(platform), but some of the other platforms too. A good port is quick, works compatible, accurate and with minimum amount of iterations.

2. I do like the Unicode Perl port. Since it states in the book that this port uses characters
9585 and 9586. Which would be better with the PETSCII characters to build the maze. The statement can go inside or outside the loop if it is been placed correctly.

3. I think the Pikachu is pretty interesting to me. It says that it is to be programed purposely to look like the dialect of Pikachus. So that it can be used by them(?). I found it actually interesting to only coded with 3 valid syntax(which is what Pikachus are belived to speak): pi, pika, pikachu.


Midterm

I'm planning on developing a FPS shooter game(with low-poly models, probably more cartoony). Player can move around, sprint, crouch , Jump and shoot. I'm still thinking about whether to make this game shooting NPCs or two players shoot each other. I came up this thought when I'm waking up from my bed and struggling to get up for school. In my life, I struggled things in my head very often. It feels like two people are fighting inside my head when I'm making decisions. So I'm thinking to make this feeling into a game which represents my life somehow. In addition, I read some articles about how the network in unity works, if it is possible(if time left after I finish the single player model), I would try to incorporate network for two players("Get up from the bed", "continue sleeping") to fight each other. The difficlties that I might encounter might be 1)the network.  2)the player shooting animation(since in the FPS, player could only see hands from the camera). 3)the particle effects when bullet leaves a damage. 4)The floor(level) design

Midterm

The problem is the networking, it was trying to sync the variables through the players. The other problem I encountered is the raycasting is not working. And small adjustment of the player took some time. I think I'm changing a lot of the game designs. I will change it to single player and AI enemys will chase me and player will try to avoid them, destroy them. I enjoyed most parts of the game since I learned and practiced a lot of the mechanics. And when I get the network working and played with my friends, it was enjoyable.

Midterm

Generally the project is going great for me, since I changed my theme from struggling get up to struggling get some sleep.(player try to fight with the things that keeps me awake in 3AM and find the bed somewhere in the map, in one of the buildings). I felt the concept is more suitable. The current problem for me is the animation, the animation is working but in a strange way, enemy animation would not stop at some situation. The task left is to import the other enter-able buildings and two more enemy models into Unity. Since I like pixel feeling art although I'm not particularly good at it,  the gameboy enemy model surprised me.


DevLog 31

1. Apple defines that there are four types of prototypes: role prototypes, intergration prototypes, implementation prototypes, look and feel prototypes. Role prototypes are the ones that only show what a design suppose to do. implenmentation is illustrate what should be made to perform. intergration is a mixtrue of all four prototypes. Look and feel prototypes is the design that related to interaction. 
2. look and feel prototypes. it is designed to illustrate how the interface would work other than how it actually would work.
3. look and feel prototypes. it is designed with a pizza box to test its texture and the feeling of holding it. (weight, size...)

GoneHome
I think this project is going great for me, I feel like I'm learning more about modeling and texture from my teammates. The problem I encountered is that the Zoom in script transition needs to be smoothed. I'm still working on fixing such problem. The other problem is that the github conflicts, I learned more about how to fix such problems and the better way of doing pull request.Yes, I have done a code task of the movement project. And I will be doing the animation and the setting up of the locker door. No, but I will be helping my teammates making more models and texture. There will be a list of things that need to be modeled.


Final DevLog 
My final group project concept is to make a replica game of Gone Home. Due to the limitation of time, we decided as a group to finish a replica of a room. The scope of one room is fitted in our time perfectly and we had time to make most objects and details in the original game. I mainly worked on programming and all the interaction animations in the scene. In the beginning, I made the player control with crouching so that our team will have a simple player to test with. Then I did some minor help on the script of object interactions. In addition, the zoom in controller for the player. Later I worked on all the animations in the scene, drawers, lockers, closets. In the end, I helped with modeling and texturing the drawer with clothing inside, debug of UI manager, colliders on interactive objects. The two things that went right for me is the player controller and coding of the animation of interactive furnitures. Because I learned how to work with teammates’ scripts and it went really well when we look through each other’s code and communicate. The first thing that went wrong in the beginning is the UI detection of interactive objects, it is always showing wrong UI when the raycast hit the object. We improved the interaction together and figured out a way of organizing all these objects. The second thing went wrong I think is the zoom in controller, in my perspective, I think the zoom in should be smother and slower, but it went wrong when we tried to fix such problem still not working like we wished(smoothing, coroutine etc). My teammates suggest that we are spending too much time on this minor thing, we should focus on more important elements. Which helped us organized our project better and we had time to make lots of details of the room.
