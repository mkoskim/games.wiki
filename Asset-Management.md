# HOT TOPIC: D <3 ASSIMP <3 Lua

**The best possible option** for a game would be asset set specifically produced and tailored for that game. A set that fits seamlessly to each other (scaling, colors, materials), which is just complete enough for the purpose, and works well inside the code without needing any tweaks.

To get one, you have basically three options:

1. you make it by yourself,
1. some of your friends are willing to do that for you, or
1. you pay someone to do it.

**Do it yourself?** Learning to use 3D modeling tools to create a beautiful assets by myself has revealed to be a huge job. With full time job and all the free time activities - like programming - I have seen that I just don't have enough time to prioritize learning 3D modeling skills high enough to make it happen any time soon.

**Ask someone to do it?** To the second option, I am too shy to ask some of my friends to do me such a huge favor, and yeah, sadly, I can't put much money to get a 3D asset for my freetime project.

**My option** is to try to browse through huge amounts of freely available models, and try them out. Previously I was using self-made Wavefront object file loader. To be able to support more different object file formats and ease finding pieces to my asset library, I decided to start using ASSIMP as a loader.

**ASSIMP & Blender:** One of my big dreams with ASSIMP was that as it has some support to load Blender files, and as Blender users are mainly 3D modelers, not programmers, there exist some simple, but very nice looking free games in .blend format. My big idea was that if I could load those assets to my code, I could reproduce those games on my own platform.

**So far, so good,** one of the problems is that models you have gathered from various sources rarely fit together seamlessly. For that purpose, I would need a post-load processing to fit chosen pieces to the game: change their axis, scale them, move their reference point and so on, and so on.

For that purpose, I eventually thought that a script would be the best. You could store a script to make post-processing to the same directory with the models, and would not need to specify at compile time, what models you are using. I shortly evaluated few possible interpreted scripting languages to this purpose. Python would have been my number one choice, but sadly the runtime is very, very large. I eventually ended up to give Lua a chance: I was already familiarized myself to that language when writing plugins to another game, and Lua's design principles being light-weight embedded scripting language sounded very promising.

So, here we are now: I need, I absolutely need to work to get Lua and ASSIMP to work nicely together with the interfaces made for shaders. Let ASSIMP do the low level work, let Lua do post-load processing aided by D-based backend, to get models for my asset manager at D side to upload them to GPU.

**In my dreams** I have finished this D + ASSIMP + Lua asset loader & manager. I have used it to make those post-load processings "permanent" by applying them offline (load, process, save new version). In my dreams, I have been able to collect with various ways a good, consistent and compatible asset sets to quickly make game prototypes, using bit more nicer looking objects than just plain cubes.

- - -

Sketching... Other readings:

https://github.com/mkoskim/games/wiki/Assets:-Coordinate-System
