## 12/18: Final Project Post-Mortem
Our project was to replicate Mario 64 as best we could using Unity, specifically one of the earliest levels called Whomp’s Fortress. We built out the majority of the map, save for a few side sections. In the interest of time, the big Whomp King boss at the end was cut as well.

Personally, I worked on several scripts used on the game, specifically those associated with damage, enemies, and collecting powerups (in this case, the star that player needs to pick up to win). In addition, I created models for and painted the Whomp and Thwomp enemies (the two types of enemies that try to attack by falling on and crushing the player). On top of that, I also co-created the music for the game alongside Michael.

Overall, my favorite part of how our project turned out was how well the game came together visually. I was pleased with how genuinely Mario-esque the game came out looking by the end. Secondly, and more importantly, I felt that my teammates and I managed to be there for each other when needed. One moment that stands out was when Koken was able to help Michael resolve an unexpected GitKraken issue that was preventing Michael from being able to access the version of the game scene that the rest of us had or to push any of the important changes he made. This was but one moment of several.

On a personal note, I felt like I was often falling behind on personal deadlines that I set for myself, and as a result I feel like I didn’t get in all the features I could have. Additionally, the fact that the Whomp character models that I created often wouldn’t import into my teammate’s Unity projects for some reason created some issues. I would have to save backups of the model to re-import into my copy of the project after a few merges into master in order to get functional Whomps back into the game, which was frustrating.

Nevertheless, however, the project was an enjoyable experience overall.


## 11/21: Mario 64 Clone, Devlog 1
So far I feel fairly comfortable with the tasks I have on my plate, though I am wondering if we’re doing what we need to get everything done in the long term. To that end, the team and I started putting together a long term schedule in Google Calendar where we can play schedule tetris of a sort and see what tasks we can really fit into the coming weeks. Hopefully this will help us stay focused and productive.
In addition to writing code for objects like stars and coins, I’ve spent the project focusing mainly on creating scripts prefabs for the three enemy types present in the Whomp’s Fortress level of Mario 64. The Thwomp, the big, block-shaped enemy that repeatedly smashes itself into the ground in hopes of crushing the player, was giving me trouble for a while when I found it wouldn’t respond to collisions properly. Instead of rising back up in the air to it’s original position after running into the ground, the Thwomp wouldn’t detect the collision for whatever reason and would remain ground-bound. I managed to get around this by using coroutines to write a function that would check to see if the Thwomp had moved since the previous frame during it’s descent. This solution ended up working, and serves as a handy alternative to the OnCollisionEnter() function as far as our purposes go.
I haven’t yet modelled anything in Maya for the project, but starting probably this week I’ll be modelling the enemies as well as doing the coding for them. I anticipate that this will be refreshing change of pace.

## 10/31: "What Do Prototypes Prototype?" Response
The four types of prototypes mentioned in the article are role, integration, implementation, and look-and-feel prototypes.
Example two was a look-and-feel prototype because it didn't delve too deeply into how the intended design would be implemented so much as experiment with it's aesthetics.
Example ten, the pizza box prototype of an architect's computer, was in part a look-and-feel prototype based on the fact that it was intended to test how comfortable a user might be with the prototype's look and feel. Example ten was also partly a role prototype, on account of how it was used to identify how and under what context the computer would be used.

## 10/17: Autobio Game Milestone 3
Work on my autobio game is coming along relatively smoothly. I struggled to create a tree object in Maya at first, but I was able to figure out a better way to make one than I'd been using before. I've also added a more fully developed "notebook" Maya object to the scene and adjusted for the problems I'd been experiencing when the game was exported to WebGL, particularly the way the mouse would become extremely sensitive. From here on out, then, it's mostly tuning gameplay and spiffing up the scene aesthetically, although...

...There is at least one tricky obstacle I'll need to look into aside from the above. I've found that whenever triggers in my game instantiate several objects at once, the game freezes for around one second when exported to WebGL. This is an eternity in gameplay time, and some kind of workaround for this is probably worth finding.

Otherwise, I'm enjoying seeing new gameplay features, such as the way the reticle now changes color when pointed at a Thought object, as well as new aesthetic features, such as the tree, appear in the game. Watching the game "learn to do more stuff" is particularly rewarding.

## 10/10: Autobio Game Milestone 2
Progress on my autobio game continues!

The main issue with the game as it stands so far is finding out how to make the game less "wander-y," in other words to keep the player's experience from consisting entirely of walking around in random directions hoping they run into a trigger that makes collectible objects, that is to say "thoughts," appear.

To solve this, I'm experimenting with adding other collectible objects to the game world, other kinds of thoughts, that appear before the player enters a trigger. Hopefully these will draw players to certain areas of the game world where they can encounter triggers in a way that keeps their wandering from feeling totally aimless.

So far, the game's scope is relatively the same, though I foresee having to cut a lot of the aesthetic detail I would have to put into the world if I wanted it to fully resemble my backyard. I was intending to build most of it out of Unity primitives, save for a few Maya objects as per the project requirements, but even that may be too big a task to finish on time. Perhaps I can only build a portion of my backyard, or find a way to evoke it's appearance using fewer shapes.

All that said, I am having a good time finding new ways to make gameplay more interesting. It's also nice to see the game's visuals begin to evolve as I start putting Maya objects into the level. I'm eager to see how the whole thing comes together!

## 9/26: Autobiographical Game Concept
My autobio game revolves around something I, as an obsessive note taker, deal with on a frequent basis: writing all your ideas down before you forget them. 

The game revolves around the player roaming around a small-medium game world, a representation of the backyard I pace around and daydream in when I'm at home, searching for ideas. As they wander they may step through hidden triggers that cause a bunch of "thoughts," small flying objects, to appear. Thoughts buzz around in the air erratically and disappear after a few moments. It's the player's job to collect as many of these stray thoughts, "writing them down" as it were, as they can to earn the highest score possible.

I know that I'll need to learn more about raycasting for this project, so as to allow players to collect thought objects that they're directly looking at. I'm a little rusty with raycasting so this could get challenging, but so far it looks like this could be an essential element of the game. That said, I'm confident I'll be able to figure it out.

There are also a few aesthetic challenges, such as modelling a tall tree in Maya, as is my current plan, as well as getting in all the visual detail of the scene (my backyard has quite a number of notable objects in it), but my biggest concern so far is on how to maximize the fun of the game's core mechanic. What's the best way to make frantically collecting flying objects interesting? Will players be content with wandering around the game world until these objects appear, or would it be better if they had hints to point them in the right direction? To approach this, should I adjust my level design, my mechanics, or both? Which route(s) will be the most time-considerate to implement?

These, as they say, are the important questions. Fortunately I have a few ideas of where to start, and I look forward to putting them to use. 

## 9/26: _10PRINT_: Chapter 25: "Rem Ports to Other Platforms"
1. A port is an adaption of a program or, in our case, a game, from one kind of hardware system to another. The quality of the ported game depends a lot on deciding what was "valuable" or important about the game on the original hardware and selectively making sure those aspects of the game remain intact when the code of a game needs to contend with the operational rules of a different machine.
2. Probably a rather popular opinion, my favorite port of 10PRINT was the one written in Perl with adjustments made to allow it to use characters 9585 and 9586. I would agree with the authors on their choice to present this particular version of the Perl port. I would agree that their selective improvements over the base version of the Perl program, particularly the use of the characters mentioned previously, are warranted. Porting by the authors' definition, after all, is about deciding what kind of tweaks should be made to a program to preserve it's essence. By presenting this further improved version of the Perl port the authors did just that, using their judgement to identify a better way to port a program.
3. One esoteric programming language that tickled me was Piet. While I don't claim to fully understand how it works just yet, I find the idea of using visuals to create a program very interesting and natural-feeling alternative to coding using characters.

## 9/19: _10PRINT_: "Introduction"  
1. "Platform studies," as defined in the _10PRINT_ book, is a facet of Critical Code Studies that examines how the machines and software on which a piece of code is running affects how programmers write that code and how it can be used.
2. The "1" inside the "RND(1)" function acts as a seed for the pseudorandom number that is generated by the RND function.
3. The "10" of the code represents the line on which the code is written. This line number is referenced at the end of the code after "GOTO" to allow line 10 to repeat indefinitely.

## 9/12: My Apartment in Unity 3D  
Bask in the glory of my apartment: https://neon-android.itch.io/my-apartment  

## 9/10: "The Door Problem"
By presenting such a long list of roles that exist in game development, Liz England shows that there are, well, many roles in game development. England mentions upwards of 35, but what’s equally impressive is that England can come up with over 30 different questions a game designer alone needs to answer, and all of these about a single object in a game, in this case doors. One could probably ask the same number of questions about windows, stairs, rocks, cardboard boxes, trees, people, animals, vehicles, and so forth. And who’s to say that the other people on England’s list aren’t trying to answer their own lists of 30-plus questions about the same these objects?  

All in all, game development is a huge number of tasks. England’s punchline, however, is that each runs the risk of being completely ignored by the player. England makes no attempt to sweeten this point. Their role in writing “The Door Problem,” as they declare, is to address the “impression that game design is flashy and cool and about crazy ideas all the time,” and provide more realistic context as to what game developers, in any of the myriad roles they describe, actually do.  

Speaking of, England’s description of these roles are often interesting, and at times unexpected. I personally found the QA tester’s role agonizingly tedious. Others in the game development process, such as the gameplay and AI programmers, may need to undertake similar testing work themselves, but it seemed to me that their jobs compensate for this in ways that a QA tester’s job does not. In fact, I was kind of drawn to the fact that programmers get to play with logic, design systems and otherwise get creative with devising ways to make a game work. Meanwhile on the visual side of things, I was surprised that the character artists England describes would be so disinterested in non-character objects (as England implies when they write that character artists are disinterested in things “until [they] can start wearing hats” ). Given that the other visuals of a game, such as environment aesthetics, lighting and such, can be relevant to a character’s appearance, I found it hard to believe that character artists could always be successful this way. As such, I wouldn’t be surprised if many character artists in the industry, perhaps those working in environments different to the kind England may be familiar with, don’t necessarily conform to this description.  
	


## 9/5/2017
Hello! Welcome to my fabulous devlog. Please enjoy your stay!
-Nick