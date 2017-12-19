# The Door Problem
* What's the main point of this post?

I think the main point of the post is to demonstrate the process of game development and the involvement of different positions. "The Door Problem" merely focuses on the creation of doors in one single video game, but, from the post, it is clear that the process of creation is a lot more complicated than game players can imagine. Every single aspect of the development of a video game involves a great amount of hard work and collaboration. 

* Which job sounds the best/worst?

As for me, the job of the monetization designer sounds the worst because it seems painful to think of games while also considering how should money be involved in the mechanics. I personally like the jobs of the creative director and all artists, as I am fond of system design and art design in general.

* Did any of the jobs surprise you?

I found Lighter the most surprising position because I was not even aware of the existence of this position before.

# 1O PRINT

## Week2

* What the heck is platform studies?

It is a study of the connection established between code and the platform it is running on, from a humanities stand point.

* What does 10 do?

10 is the most conventional starting line number in Commondore 64 programs. It leaves room for more lines to be inserted later on.

* What does the 1 in RND(1) do?

RND is a random number generator. However, by having 1 as an argument, it will always produce a number using the current seed. The number generated will be the same.

## Week3

* what is a "port" in game development, and what makes a "good port"?

Porting is adapting a program from one platform to another. There are lots of considerations involved in the process of porting, including usability, playability, proximity to the original, etc. A good port is when a programmer priorities the important tasks in a well-balanced manner and recreate the program on a new platform.

* which of the 10PRINT ports do you like or dislike the most? what does the book say about it? do you agree?

I like the Unicode Perl port the most, which allows the maze to be built with a loop. The book says it does not completely match the appearance of the original 10 PRINT, but it nevertheless enhances the appearance of the output. I think adaptations that result in enhancement of certain aspects, for example appearance of the system in this case,  are a good approach despite the final products might be slightly different from the original. 

* look at this list of esoteric programming languages... which is most interesting to you, and why?

I find Brainfuck the most interesting of all listed programming languages. I think the name of it vividly describes the experience of coding in this language, and it is impressive that it is designed for extreme minimalism.

# Midterm

* Milestone#1:

My game will be an authentic depiction of me trying to find my cat in my apartment. 
In the game, the player character will have to wander around in my apartment and look for clues which may indicate where the cat is. There will also be a depression indicator in the game, and as the player spends more time searching for the cat, the more they will get depressed. If the player cannot find the cat before they fall into complete depression, they will lose the game. The first difficulty that I can foresee at this point is to map out all the clues and hints in the game world. In addition, I may have to spend some more time on building the depression indicator which mostly functions based on time, but may also be affected by the objects that the player chooses to interact with.

* Milestone#2:

I have been spending a lot of effort modeling characters/objects for this game over the past week. I think mechanics wise, the scale of the game is very good and totally completable. The prototype I have right now is one complete game that includes win/lose conditions, player interactions, decision making, etc. However, I'm worried that I might spend too much time on the visual and storytelling aspect of the game, as I have already found myself trying to do 3d character animation for the project (which consumed the majority of my time and did not really work out as expected). I will definitely reprioritize my tasks this week and finish modeling the essential game objects before moving onto animation and tuning. 

But working hard and trying to reach my expectations on the appearance of my game is something I do enjoy throughout the game development process. 

* Milestone#3:

I think my game is going well in general, slow but on track. Artpassing can be a very long process depending on how good I want my game to look in the end, but I will try not to set the goal too high and do the best I can during the remaining week(or weeks) before deadline. What I have to do right now is design and model more objects for the player to interact with and, if I have time left, animate the main character. The surprising part throughout my development process is how I finished the coding part very quickly, which might partly because the core mechanic of my game is simple. 

# What do prototypes prototype?

* according to Apple, what are the 4 different kinds of prototypes?

The four kinds of prototypes are role, look and feel, implementation, and lastly, integration prototypes.

* what type of prototype is example 2, and why?

Example 2 is a look-and-feel prototype, since it asks for feedback on how the appearance of the artifact affects actual user experience. Users should be able to know what can and cannot be done with the artifact via a visual representation.

* what type of prototype is example 10, and why?

Example 10 is a look-and-feel prototype because it delivers the approximate appearance and sense of touch of the final product to its users.

# Devlog Final Project

* how is this project going for you? are you feeling like you want more to do, or do you feel overwhelmed?

I feel like doing the right amount of tasks for the project for now. 

* talk about one dev problem that happened, and how you solved it... some tricky code? a broken git thing? how to tune some values? etc

One problem occurred when I tried to build a pause menu in the game where it contains different tabs that players can navigate through. I didn't know how to have the buttons highlighted when the corresponding tab is opened, but then I solved the problem by making a highlighted button sprite cover on top of the original button.

* have you done a code task? what was it? if not, what will it be?

Yes. I made the UI Manager.

* have you done a Maya task? what was it? if now, what will it be?

I have been doing a lot of texturing/UV tasks.

# Project Post-Mortem

* (a) describe the project concept and its scope

The project is to recreate Samantha's bedroom scene from Gone Home with the same game mechanics and in-game environment. We wanted to make the game as close to original as possible, but knowing that the room contains a large number of 3d assets, we decided to start with recreating the large and interactive furniture and leave the smaller assets to the very end. Mechanics-wise, as the game is mainly about exploration, we considered object interaction as the core of our game. Also because we are essentially just building one room out of an entire mansion, we wanted our cloned room to be its own game. So we took out the narration part of the original game and made the room purely a bedroom open for exploration. 

* (b) describe your contributions to the project

My job was mostly texturing the models. Gone home is an extremely visual-heavy game and a lot of the 3d assets require fairly complicated texturing (ex. doors, stereo, cassette tape, lamps, nail polish bottle, etc.) I had to go into Maya and edit the UVs of these models so that the textured materials can work well. My other task was to build the UI system including the pause menus and the pop-up text cues of object interaction.

* (c) 2 things that went right and why

Of all the textures I made I loved the eraser the most. The eraser was the first object that I tried to edit the UVs and it was hard at first trying to figure out how UV works. But once I got to know the basics of UV, it became much easier to attach the 2d image texture files onto the 3d models. I was happy to have the eraser nicely textured with 'SquishMaster' written on top. 

The popping up animation of the ui texts was the other thing that I was proud of. It did not take too much time for me to create since Unity animation curves are pretty handy. But I liked the juiciness this simple animation added to the ui texts.

* (d) 2 things that went wrong / what could be improved, and why

Personally I really wish I could texture the stereo better. It was the most complicated object I've textured so far. What I did was taking screenshots of the stereo in the game and trying to wrap the image around the model. I reorganized the elements on the stereo in the screenshots to match the image with the UV map, yet the outcome was not as good as I expected. The image file was still distorted when I tried to attach it onto the model, so I had to edit the UV map point by point in order to make the texture look better. 

Also we didn't have the time to build out the interaction with the tv where the player can turn the tv on and off. The tv also has the same functionality with the lamps as it lights up when turned on. We never really get a chance to think of put these interactive elements together and finish the interaction. I think part of the reason is that we were always caught up on the small bugs in our projects as we progress so we didn't actually have time to build something new.