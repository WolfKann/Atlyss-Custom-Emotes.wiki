
Moving back to your Base Mod Folder

We're going to setup the "Emote Package" Now

<img width="344" height="170" alt="image" src="https://github.com/user-attachments/assets/962d7971-cf45-4586-801b-60868d367fc8" />

Right click, and once again find the Emote section and select "Emote" this time

<img width="1610" height="825" alt="image" src="https://github.com/user-attachments/assets/0d7c637a-6d2e-40dd-bb38-adbcce622d49" />

Name the new package whatever Emote you want

<img width="1632" height="493" alt="image" src="https://github.com/user-attachments/assets/e0d24dac-b102-45e5-8587-3aad83c17b92" />

On the Inspector you will have options for selecting the Emote's Sprite Icon* Icon **(this is required)**
* Sprites are a transparent-possible image that renders in game
a background icon (for when it appears on the emote wheel but not hovered over/selected) ## (this is NOT required)
and an "active" background icon (for when it appears on the emote wheel and is hovered over/selected) ## (this is NOT required)

<img width="550" height="235" alt="image" src="https://github.com/user-attachments/assets/a6201440-eccb-44db-b949-1f1c4eb3553a" />

You can also set the Emote's Name, which will appear in the Emote Wheel in game.

Emote ID and "Is Vanilla" is an internal value for the Emote Wheel mod to assign. ## _**LEAVE THESE BLANK**_

You will now have two options for Emotes:

**IF YOU ARE MAKING A LOOPING EMOTE:**

"Init" looks for an animation file that is NOT looping, that will transition into a looping action (your character moving to the ground to SIT, for example)
* Do note In Animation files there is a checkbox to select called "Looping" to determine if an animation clip is a looping one or not.

"Loop" looks for an animation file that IS looping (the actual "sitting" part of an animation)

Init animations are not required if you want to immediately move someone into a simple looping pose, but are recommended for polish.

**IF YOU ARE MAKING A SIMPLE NON-LOOPING EMOTE:**

"Init" is where you will put your NON-LOOPING full animation, you will leave Loop as "None (Animation Clip"

Exit Time:

Time in seconds that it takes to "transition" out of the animation,  1 = 1 Second, 0.75 = 0.75 Seconds

Transition Duration: How long it takes to Transition from the base game animations into the "Init" Animation, AND how long it takes to transition from the "Init" Animation to the "Loop" Animation (if applicable)

Transition Offset is just an Offset before the transition starts, I'd recommend leaving it at 0 in most cases.
