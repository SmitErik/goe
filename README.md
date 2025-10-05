# GoE Craft Test Documentation
> By **Erik ($mitE) Smit**

## Opinion
Throughout the tasks I learned a lot, but I also struggled far more than I initially expected.

The biggest challenge for me was exploring and using the small and intricate details of the Molang language. Although there is official documentation available, I found it difficult to progress even with its help. There are very few examples provided for the use of certain functions, and for some I could not find any help even after extensive searching on the internet.

The greatest difficulty came from the difference between the Java and Bedrock editions of Minecraft. Many tasks would have been significantly easier to accomplish in a Java environment. Another issue was that, while in-game I could already use the new /execute commands, while in functions the old version was still in effect, which is much more limited, less versatile, and harder to work with. This could have been resolved by enabling *Experimental Features*, but the task descriptions explicitly prohibited this.

There were parts of the tasks where I tried many different solutions, yet unfortunately, I still couldn’t fully meet the requirements.

In this case, I decided to omit the documentation of the files, since I didn’t feel it was truly necessary — the file structure itself is quite self-explanatory. It is true that some functions could have been made more readable/understandable with additional comments, but currently this is present only in a few of them. In the future, I would certainly provide detailed documentation for larger projects, but first I still need to gain more experience in identifying which parts of the code are truly worth commenting. (Sometimes less is more.)

## Task 1
It may have been the first task that I was not able to complete exactly as required. As the task documentation states, I had to animate a door using entity components. However, neither the official documentation nor any solutions I found online worked for me. I did come across a promising approach on the page [Detecting Other Entities](https://wiki.bedrock.dev/entities/detecting-other-entities), but unfortunately none of those solutions were successful in my case.

In the end, I solved the detection of player approach using Command Blocks. I know this was prohibited, but I preferred to deliver some form of solution rather than submit it incomplete. I also understand the reason for this restriction: to make the solution more universal, without requiring additional entities/blocks to be placed for the gate to function properly.

To avoid continuous ticking functions, these Command Blocks are only active when the Task area is visited. Once the player leaves the Task area, the Repeatable Command Blocks also stop functioning.

**Completed parts of the task:**
- Custom gate entity with unique model, animation, and behaviors
- Sound effects when the gate opens and closes
- Simple text output when opening/closing
- Simple particle effect when opening/closing
- Can be used multiple times by the player

**Incorrectly completed part of the task:**
- Player approach detection: implemented with Command Blocks

## Task 2
This task was also quite challenging for me. Several times, in fact. But in the end, I believe I managed to implement it fully in accordance with the requirements.

Creating the model and animating it took a great deal of time. I know that in the future I won’t necessarily need to create the models myself, but I preferred to work with a custom entity that fit the assignment. The animations were particularly hard to make because I wanted to achieve the bonus point for this task – making sure that whichever point the wheel stops at, that effect is applied to the player. This required me to create several different animations, one for each effect. I am not sure whether there is a simpler solution to this, but this approach worked for me.

I experimented with different kinds of effects and in the end I was able to come up with some fairly good ones. Due to time constraints, some effects are quite simple, but I am confident that I could create more complex ones as well.

I did not fully understand why it was necessary to create a custom button entity. It is much more complicated to operate such an entity and place it in the correct position compared to a standard Minecraft Vanilla button.

**Completed parts of the task:**
- Custom wheel entity with unique model, animations, and behaviors
- Custom button entity with unique model, animation, and behaviors
- Pressing the button activates the wheel
- After 2 seconds it switches to a random finishing animation, which also lasts for 2 seconds
- Once the spinning ends, the effect linked to the corresponding animation is applied to the player who initiated the spin
- Continuous message feedback informs the player which effect they received
- Particle and sound effects during the spin
- Can be used multiple times by the player
- No Command Blocks used

## Task 3
Out of the three tasks, this one was the closest to me. About a month ago, I started creating an Obstacle Course Adventure Map in Minecraft Java edition, where I also built a similar Battle Arena. This meant that my knowledge was still fresh, and I was able to apply it effectively to this assignment.

However, I still ran into various obstacles, the biggest of which was once again the difference between the Java and Bedrock editions. Even so, I was able to put together a well-functioning Arena.

The instructions did not explicitly state what kind of button should be used to start the Arena, and for some reason I immediately thought of the custom button entity I had created for the previous task. Since I had already spent a lot of time struggling with that button, in the end I decided to start the Arena with simple built-in buttons. These trigger functions via Command Blocks. If I interpreted the description correctly, Command Blocks are allowed in this case. But even if not, as I mentioned earlier, I could have solved it with the custom button entity as well.

I also added a new custom item and a custom entity to the game. The item is a Battle Flail, essentially a retextured Diamond Sword. If I had wanted, I could have added additional special components quite easily, since the foundation was already there. The custom entity was the Ghost, which I created during my preparation following the [Beginner's Guide](https://wiki.bedrock.dev/guide/introduction.html) provided in the Test Resources.

The implementation of the waves and the countdown was not very different from what I had written in my Java project, so I was able to reuse much of that. The Kill Counter, however, caused difficulties, because in Bedrock there is no built-in function for this. As a result, I had to overwrite the entity files of every enemy in the Arena so that an event could be triggered when a mob died.

The Boss was also created in a similar manner. I wanted to implement the Health Bar bonus task as well, but since Bedrock does not have a simple `/bossbar` command, and it would only be possible with a very complex workaround involving multiple commands and using an existing Minecraft Boss, I decided to skip it. I also knew I wouldn’t have had enough time to implement it properly.

Victory detection was simple, since for the Boss it was enough to run an event upon its death. Defeat detection, on the other hand, was more problematic. Just like with mob deaths, a player’s death cannot be easily detected either. However, I found a rather clever solution for this ([On Player Death](https://wiki.bedrock.dev/commands/on-player-death)), which I was able to adapt for my purpose. The only drawback is that this function repeats on every single tick (as defined in `tick.json`), which could slow down the game experience. However, since it is a small function, the impact is almost negligible.

Regarding defeat, I also wanted to set the player’s respawn point (`/spawnpoint`) at the start of the minigame when pressing the button. But for some reason, this command would not work inside a function, no matter how I tried. Therefore, after the starter Command Blocks there is one additional Command Block specifically for this purpose.

I faced a similar problem with playing the music. If I tried to start the music immediately upon pressing the button, it did not play. I had to delay it a bit for it to work properly.<br>
*(Although even so, there were rare cases where the music did not start. Since this issue only occurred once or twice, I did not make further changes.)*

*Note:<br>
The large file size of the third Add-On is due to the background music played during the battle, which is quite large in itself.*

**Completed parts of the task:**
- The battle starts upon pressing a button
- Three different buttons, each starting the battle at a different difficulty level
- Four different handcrafted waves, increasing in difficulty, with the final wave featuring only the Boss
- Countdown and title message before each wave
- The next wave begins once the previous one is defeated
- Boss is a Vanilla Warden, who summons melee skeletons to aid him. The Boss does not harm its minions
- Victory triggers a sound effect, title message, and random rewards (depending on difficulty)
- Defeat triggers a title message and teleports the player back to the starting area
- Particle effects upon enemy summoning
- Custom item (Battle Flail) and custom entity (Ghost)
- The player can replay the Arena multiple times
- Music plays during the battle
- Player set to Survival at the start of the fight
- Starting equipment provided to the player

**Uncompleted part of the task:**
- Boss Health Bar