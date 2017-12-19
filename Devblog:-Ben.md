

1. I find the term "designer" to be extremely vague in regards to game development. Is the designer the person credited with "making" the game? Is the designer in charge of the visual side or mechanical side? Even after finding a quick definition on google, I still find it fairly confusing. This post was written to provide an example of a situation that might help the reader to better understand the role of the game designer. In one line, the author essentially summed it up: "I wrote a doc explaining what we need doors to do". That's what designers do. They tell the other team members how something should be formatted into the game.

2. To be honest, I'm still unsure as to what exactly a designer does. In my naivete, I would answer this question by saying: "I want to be the designer! I want to be the creative director! I want to be the person who tells everybody what the game should look like, be like, and feel like!". But, unfortunately, "Game God" is not a real job. So, to answer the question, If I'm not working solo, until I get a good grasp on the "true definition of what a game designer's role is", I don't quite know which job best suits me. 

3. I was surprised by the "Art Director" role. I initially thought that the artists would crawl back to their cave and rip each other apart until they decided on an art direction. It sounds as if the art director determines how the game should look. Nothing gets by without his saying so. Of the three criteria (looks like, is like, feels like), this role, at least, fulfills one.



Assignment 2: 10 print

1. The platform study was essentially a deep analysis of the operating system, coding language, and manner by which the computer comprehends the code. This is not to be confused with the article's "cultural understanding".

2. The "10" in 10 print refers to the specific line number referenced. 

3. The RND(1) statement is basically a randomize statement that carries a seed of one.


Assignment 3: 10 print round 2 (ports)

1. movement of a project from one device (platform) to another. A good port is one that keeps the feel of the original project and uses the benefits of the new console.

2. I was a fan of the white backdrop port for Apple 2. Though the diagonals were parted, I found the port easy to read. The color scheme was less menacing. The slash differentiation was easy to determine.

3. I liked Piet the most. It was entirely visual. Code, in my opinion, is incredibly dull. Of all the esoteric programming languages, Piet seemed to be the most "designer" tailored.






MIDTERM DEVBLOG:


Title of the game: The Temple of

Quick Note: Though this isn't a "memory". It is a recurring dream of mine that highlights many of my interests and metaphorical character traits. One should be able to "get me" by playing this game.

Story Summary: The year is 1915. WW1 rages on leaving the known world in a broken state. Empires collide in a spectacular show of steel and steam. You are an agent of the allies. But you're not just any agent, you're a treasure hunter. Your task is to venture into the long and forgotten tombs buried beneath the sands of Egypt. Uncover wonders beyond your wildest imagination. Fund the empire. Survive the shadows. But beware, the world beyond is shrouded in mystery. You never know what lurks beneath the desert sands.

Gameplay Summary: Your objective is to progress through as many rooms as you can without dying. The game will ramp up in difficulty as you go. Find treasure and loot as you go from room to room. Use loot to better your character. Sell treasure at vendors (in the tomb) for better "specific" loot or abilities. Each room is procedurally generated. You may not return to a previously visited room. As the loot gets better, so too do the enemies you "might" encounter. Each tomb is divided into 10 zones of varying room counts. Zones are represented by color themes. Winning the game unlocks different character traits that can be applied towards the start.

Disclaimer: This game is subject to change... Scope and all that



Midterm Devblog 2:

Well, that was rough. A lot of annoying things have crossed my path, but all seems to be going well. At this point, I've accomplished two major things. The room generation is complete. They need some decorations, but they are essentially finished. I have also programmed the enemy spawning/chase mechanics. The player currently has infinite health, so the enemies don't do anything at the moment. I'm thinking of adding enemy spawn rate and speed variables to allow for an increased difficulty as the player progresses.  What's left to do? I need to do some maya modeling, I need to add a way to lose (that should be quick, simply if the enemy touches you), I need to add a scoring system (openable chests, little gold objects littered around, randomly spawning obviously), perhaps i'll add a gun or armor system if I have time. What did I enjoy the most? hmm, maybe the process of designing each room? The game seems to have become a score game. How much gold can you get before you die. Though it feels, unfortunately, scoped down, it still keeps its "What lies beyond" feeling.

MIdterm Devblog 3:

The project is going ok. I've finished, essentially, the barebone game mechanics. The goal is to make it through as many tombs as you can, gathering the most gold, without dying. The game gets more difficult is progress (it should). I will be soon implementing a shop system. This means ill be adding an inventory system too (gulp). One thing I've enjoyed implementing was (though fairly insignificant) the radial progress circle. It's fun to gather gold with this element. I still have to do a ton of art. I've been putting it off. Time to implement it.


Devblog Halloween: 

1.according to Apple, what are the 4 different kinds of prototypes?
2.what type of prototype is example 2, and why?
3.what type of prototype is example 10, and why?

1. According to Apple, the four different kinds of prototypes are Integration, Role, Implementation, and Look and Feel. Implementation requires a working system to be built. Look and Feel requires the concrete user experience to be simulated or actually created. Role requires the context of the artifact's use to be established.

2. Example 2 is a Look and Feel prototype. The image depicts the beginning of a 3-D space planning application. This is an example of Look and Feel because it only represents a test of the UI featuring a constrained set of manipulations.

3. Example 10 is about as Look and Feel as a prototype can be. This refers to the design of a portable computer for architects to gather data. The experience being simulated is the act of carrying the portable computer to a construction site and being able to easily record data from different points.



Dev blog starfox 64:

For this week I helped do a few things. There will be a lot more work coming from me in the future. I converted the maya models into FBX files for an easier import into Unity. I helped Cyrus with the smart bomb feature by adding an expanding range object and script. 

Ben




StarFox 64 Post-Mortem:



Working on Starfox 64 has been quite a ride. I admit, there were some troublesome moments. We had to remove and refine a lot of elements. The end result, in my opinion, captures the feel of Starfox (Corneria specifically). This was a direction (feel over recreation) that we had to make towards the end. I believe that this was the best direction for us to go. To divide the roles specifically (though we all did a little of everything), I would place Cyrus as the programmer, Charlie as the modeler, Oscar as the level designer, and myself as the texture creator. To be more specific, I Textured everything (besides the crosshair and the dragon fighter enemy). I also modeled the current version of the Arwing as well as the existing floor tiles. I had to refine every model in Maya before texturing them in Substance Painter. My work essentially could be divided between Maya refinement and Substance Painter texturing. I took a night to try to crack Enemy AI movement (after Oscar tried) with little success in Mono-Develop. This work can be seen in the "New Enemy Movement" script. I also implemented a particle system that spawns whenever an enemy is destroyed. In terms of level design, I repositioned most of the buildings and enemies in the level. I gave the game a checkup a couple days ago and found that most of it was off-screen. I was also responsible for the proper tagging and collider assignment for every visible object. I also added fog :). That wraps up my contribution to the StarFox project. In conclusion, I believe the project went well. The game is "playable" and feels like "Star-Fox". A few things a wish went a bit better were group communication, task assignment, and pre-project planning. This project saw a lot of work being dumped on specific people at random moments. These random workload dumps lead to sleepless nights, passing out during class, and missing class (sleeping through alarms). We could've planned better to avoid these events. Some of these scenarios were also created by the random assumption of roles and tasks. We sometimes would individually take a crack at adding elements to the game without consulting the whole group, resulting in broken GitHub Merges. But, in the end, everything worked out. We finished the game on time. Everybody contributed. We made StarFox 64............sort of

