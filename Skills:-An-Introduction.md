## What are Skills?
According to [fireemblemwiki.org](https://fireemblemwiki.org/), 

_"The skill system is a Fire Emblem series gameplay mechanic revolving around the use of special abilities, called skills, which grant additional abilities to individual units which subvert the normal flow of gameplay. Learned by units both depending on their class and on a personal basis, skills possess a wide variety of effects which serve to both augment and hinder a unit's performance and capabilities in battle, and are used by both playable units and the enemy army. "_

Skills have been an important gameplay mechanic in recent Fire Emblem titles, and Emblem20 seeks to replicate that mechanic as faithfully as possible with the skills system.

## How do I add skills?
Skills in Emblem20 can be added by adding a new Ability to your character (found in the the "Attributes and Abilities" section of the character sheet) and copying the proper text for each skill into the 'description' section of the Ability, repeating this process for each skill you want on your character. Some passive skills, such as Speed +2, don't have skill text (aren't properly programmable) and their effects should be applied manually on the character sheet.

![yay](https://cdn.discordapp.com/attachments/340557696275054612/418907280919101451/skilltext.PNG)

 From a technical perspective, skills are JSON objects composed of different parameters that inform its behaviors to the system, though this isn't something you should be concerned about unless you're interested in making your own custom skills- in which case, check out [the relevant page](https://github.com/missing-q/emblem20/wiki/Skills:-Making-Custom-Skills).

To find the skills from your game package, simply select the wiki page corresponding to your package. **Make sure to copy the entire skill into the Attributes and Abilities tab, or it it'll crash the API script.**

Have fun!