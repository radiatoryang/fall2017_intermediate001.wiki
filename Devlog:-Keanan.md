Week 1:

What's the main point of this post?
The main point of this post is cut through the preconceptions of what a game designer is. While game design may be thought of as, "flashy and cool and about crazy ideas and fun all the time", England presents us with a mundane "door problem" that leads to a more realistic layout of the web of roles within a studio. A game designer is an umbrella term for any of these parts within the small army of designers England describes, and they span a wide variety of skillsets and responsibilities.

Which job sounds the best/worst?
Concept Artist or Environment Artist sound the best to me because they require visual creativity and are a couple of the jobs farther away from programming. Being on the legal team sounds like the worst to me because rather than adding to the project, it's mostly keeping the project in check and possibly vetoing content multiple members have already worked hard on.

Did any of the jobs surprise you?
The character artist description was just interesting in the context of the door. My preconception of a character artist is a concept/environment artist who works on characters, which often can define the soul of a game. To give them such a disinterested quote makes sense considering it's a "door problem", but I believe character design to be more than just adding different hats to a character. Consider the doorknob from _Alice in Wonderland_, that's what happens when a character artist gets a hold of the "door problem".

"A person is 100 doors" - Robert

Week 2:

What the heck is "platform studies"?
Platform studies is the hecking study of the systems, hardware, and platforms on which code is created. By examining the devices with which code is made, the code gains a crucial layer of context. Hardware constantly applies restrictions and makes certain tasks easier than others, thus the platform can often channel the direction of its code. Especially in the days of the 10PRINT code, the technology available then afforded very different options to a programmer than computers do now. Just as the code is a cultural artifact, platform studies makes sure we treat the system itself as part of the artifact's significance.

(2) in the 10PRINT code, what does the "10" do?
The 10 is the line number. By using increments higher than 1, programmers gave themselves room for error. They wouldn't have to renumber lines if code needed to be inserted between the original lines.

(3) in the 10PRINT code, what does the "1" in "RND(1)" do?
When a RND function is called with a positive number, such as the 1 in 10PRINT, it always produces the same sequence of pseudorandom values each time from the current seed, starting with 0.185564016 (assuming this is the first invocation of RND since startup). This allows for a consistent yet complex design across all computers.

Week 3:

What is a "port" in game development, and what makes a "good port"?
A port is an adaptation of a game (in the way 10_PRINT refers to, its code) to a different platform than its original. Platforms have plenty of unique attributes and this makes the translation between platforms more than a simple conversion. In the same way languages are translated for books, a good port seeks to capture the feel of the game as close to the original as possible.

Which of the 10PRINT ports do you like or dislike the most? what does the book say about it? do you agree?
I like the Unicode Perl port the most. The book says that it accomplishes something closer to 10PRINT's connected maze by implementing additional lines of code as workaround, but does use characters 9585 and 9586 to better approximate the PETSCII characters, resulting in a closer to fit to the original than most. I find it the most engaging to look at because of its somewhat chaotic nature due to the random generation, and I also agree that it is one of the most accurate ports.

Look at this list of esoteric programming languages... which is most interesting to you, and why?
Piet is the most interesting to me because it generates genuinely interesting art from lines of code. With AI generated art becoming more impressive lately, I find a language designed to make art from code not intended for creating visuals an interesting concept. Although, I am quite intrigued by Malbolge because it seems straight up evil.

Week 4:

Concepts:
The R train being impossible
Using a time turner to get through a day
Mass Transit Rhythm Game
Full keyboard game (or just multiple keys) to try and get out of bed*
Being in a ballet class with elementary schoolers**weird key controls

What is your game concept?
My game concept will be you're trying to survive your first ballet class as a freshman in high school. You don't know any of the french commands you're receiving, everyone around you is a 4th grader perfectly executing every movement, and you have to keep yourself from becoming so embarrassed that you leave.

What will happen in it? how big is your game world?
The game world is a single dance studio room. The teacher will call out ballet positions/movements and you have to mimic them before the music moves on or else you get more embarrassed. There will be people on either side of you correctly doing the moves.

What do you think will be hard to do? what development difficulties do you foresee with this game concept? What do you need to learn to do?
Making an actual mirror seems like it might be difficult. Properly manipulating a human puppet with a variety of keys to be able to mimic positions seems like it'll be the most difficult part. I need to learn how reflective surfaces function a bit more and probably learn a bit more of how object hierarchy and physics manipulation works (basically whatever direction the puppet takes me).

Control Brainstorming:
Left and Right for all symmetrical body parts
If key not held, body parts decay back to neutral

Flex Foot - z & m
Point Foot - x & n
Bend from Knee - s & k
Raise Leg from Hip to Side - a & l
Raise Leg from Hip to Front - f & h
Rotate Leg from Hip - d & j
Raise Arm from Shoulder To Side - q & p
Raise Arm from Shoulder To Front - e & i
Rotate Arm from Shoulder - w & o
Bend from Elbow - r & u

Bend Torso Forward - g
Bend Torso Backward - v
Twist Torso Right - c
Twist Torso Left - b
Align Arms with Torso Direction - t
Align Legs with Torso Direction - h

Week 5:

What design or technical problems are you encountering?
There must be something going on with the way Unity treats keypresses that causes it to ignore keys once too many are being called at the same time. Considering this is one of my game's central pillars, I'm either going to have to find a way around it, shrink the scope massively of the control the player has over the body, or create a new gameplay mechanic. I quite enjoy the way it works now though so I'll keep digging through online resources to try to find a way to have Unity stop ignoring additional keystrokes.

Are you changing the game design at all? are you making this game's scope smaller or bigger? how? why?
I've already shrunk the scope of the game in terms of the varieties of movement possible. The movement is now much more geared towards staying on one axis, as opposed to the planned two axes of movement. This reduction is due to the nature of hinge joints and character joints, where character joints may have been suitable but hinge joints work perfectly well and character joints seemed like they would require plenty of tweaking and possibly scripting to make work properly. Due to the change in movement, I drew up a new list of possible poses and even this list will probably not be fully implemented depending on how I can address the issue above. Overall, the scope has shrunk so far but the core mechanic is the same, and I'm hoping to keep it that way.

Which tasks are you ENJOYING while making this game? remember this is supposed to be fun!!
Testing the puppet controls are probably the most enjoyable part for me. Seeing the strange physics interactions come up in unexpected and often silly ways are satisfying in the context of the game I'm trying to make, as opposed to what might be frustrating for a hyper-realistic game.

Week 6:
Generally, how is this project going for you? good or bad? why?
I feel that the project is going well. I've tweaked my mechanics and the game is functional and elegant. I personally find it enjoyable to use the puppet but I'm curious to see what play testing reveals.

What are your current problems? what tasks do you have left to do?
UnityEngine.UI has decided to stop functioning for me, so the instructional text currently isn't working, but hopefully there's a simple piece that I'm missing to solve that. In order to finish the game I have to add the positions for the rest of the triggers and add the little ballerinas. Their geometry will be simple so I'm not worried about that but having them perform the correct positions might be slightly more complicated. Lastly, I have possible tracks picked out but I have to select a song/songs to play and keep tempo with.

Name 1 thing that felt OK / good / satisfying / or surprising while making your game?
It felt satisfying to have a sense of actual immersion in the level. With lighting and the little environment details it feels like my old dance studio and it's fun for me to re-create that memory in a funny way.

10/29/17:

According to Apple, what are the 4 different kinds of prototypes?
According to Apple, the 4 different kinds of prototypes are Role, Look and Feel, Implementation, and Integration. Role is about how the artifact will exist in the user's life/what role it will play in the user's life. Look and feel is about how the user understands the prototype. Look and feel prototypes attempt to answer the question, does the user understand the intention behind each of their actions. Implementation focuses on the technical aspects the creators hope to accomplish, and getting them functioning with whatever tool(s) they want to use. Integration is the prototype that takes all these other prototypes and attempts to combine them to create a prototype that demonstrates all the parts of these prototypes.

What type of prototype is example 2, and why?
Example 2 is a look and feel prototype because it's examining how the user interprets the system of controls the designers have laid out.

What type of prototype is example 10, and why?
Example 10 is a look and feel prototype because it gives the user the weight and size of the artifact and then examines how the user interacts with the prototype. It doesn't have the functionalities of a computer, but it does demonstrate how the user will interact with an artifact of this size, how much they'll protect it or if it'll need protection from stacked weight, etc.

Final Project Devlog 1
How is this project going for you? Are you feeling like you want more to do, or do you feel overwhelmed?
This project is actually going quite well. I feel like our distribution of work is fairly even and I've found myself in the position of coding more often which is a nice learning experience. I'm looking forward to working on models/texturing as well but I'm sure we'll need all hands on deck for that soon enough.
Talk about one dev problem that happened, and how you solved it... some tricky code? a broken git thing? how to tune some values?
I broke our github repo once by writing to the master. We recovered some of the files through github and I manually filled in any of the gaps in the code. I'm definitely not the most comfortable with Git but I've since memorized the steps more clearly and haven't repeated my errors.
Have you done a code task? what was it? if not, what will it be?
I have, I've coded all the object interactions including: player/object interactions, object/origin handling, object examination. I've also tweaked player movement and UI.
Have you done a Maya task? what was it? if not, what will it be?
I have not done a maya task so far but we have plenty of models to make so I'll start taking up objects as soon as I finish the remaining object interaction functions. The soda cans could be a good place to start.

Final Project Postmortem: at the end of the project, each group member must individually write a 300 word "project post-mortem"... (a) describe the project concept and its scope, (b) describe your contributions to the project, (c) 2 things that went right and why, (d) 2 things that went wrong / what could be improved, and why

A. This project's concept was to take the game Gone Home and recreate it as close to the original as possible. We set ourselves up well with scope from the beginning, deciding to take on the room we decided was most crucial to the experience, your sister Sam's room. This meant designing the main controls and interactions with objects, and then creating the environment present in the game with recreated assets and audio.

B. I mostly handled code and audio for this project. I coded the object interactions from the specific objects such as the cassette to the general physics, logic, and positioning of objects depending on if they're being held, examined, picked up, put back, or thrown. While this code started out simple with tweaking to get the physics just right, it slowly but surely turned into a powerhouse script that houses the logic for most everything the player does to interact with their game environment. Therefore, I found myself constantly updating comments and architecture to keep in legible and neat, as most other pieces of code talk to the ObjectInteraction script. I also implemented all the audio and sfx in the game, such as the ambient rainstorm, footsteps, and the cassette tape using 3D audio. Another contribution of mine is the shader manipulation that results in objects being highlighted when hovered over, a feature we initially shied away from including but which consistently came up as a suggestion in playtesting so was quite satisfying to put into play. Lastly, I modeled the pin object, and although I initially thought I'd be doing much more modelling since that's what I'm most experienced with, I found it interesting to play such a programming heavy role and I certainly learned plenty of new skills in the process.

C. Our playtesters consistently said that the art direction was spot on, the models and textures were fantastic and that's because we set up Caitlin and Kelsey to work on those from the beginning and they got to spend the time necessary to make the game consistently look good as opposed to us all scrambling to do an art pass at the end. I think we also chose our priorities well, and maximized our time in order to implement key interactions, objects, and functions. This led to us successfully emulating the feel of GoneHome through audio, object interaction, and ui that all make the player's interactions feel meaningful.

D. I'd say the narrative of Gone Home's environmental storytelling is what drives the game, and we didn't prioritize that particular aspect. I still agree with our choice in not prioritizing it, but if we had more time to add additional models/2D text objects, I think that's an important part of the original game. I also think with more time the things I personally just didn't get to were additional sound effects for the furniture animation and tweaking the object highlighting. The highlighting looked great and consistent at one point in the process but as the lighting evolved it now  works great with objects like the pillows, but doesn't work as well with the objects with more colorful textures. However, like with the narrative aspect, these were sacrifices made at the cost of fixing and implementing other aspects of the game we deemed more important, and I still stand by the prioritizing of the group.