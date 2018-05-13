
This guide assumes you have some basic programming knowledge, as that is necessary to make custom skills- if you don't, I suggest you check out [Mozilla's guide to Javascript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps), as that should give you all the knowledge you need.
Skills are laid out in this format:
```
{
        "name": "string",
	"triggertime": "string",
	"u_wepreq": [array],
	"e_wepreq": [array],
	"whotriggered": "string",
	"u_physmagcond": "string"-or-boolean,
	"e_physmagcond": "string"-or-boolean,
        "killcond": boolean,
        "customcond": "string with expression inside"-or-"string",
        "turncond": "string with expression inside"-or-"string",
        "rng": "string",
        "rngmod": float-or-int,
        "radius": int,
	"radius_effect": "string with [array] inside"-or-"string"
        "u_healfactor": "string with expression inside"-or-float/int,
	"e_healfactor": "string with expression inside"-or-float/int,,
	"u_hitmod": float-or-int,
	"e_hitmod": float-or-int,
	"u_critmod": float-or-int,
	"e_critmod": float-or-int,
	"u_avomod": float-or-int,
	"e_avomod": float-or-int,
	"u_ddgmod": float-or-int,
	"e_ddgmod": float-or-int,
	"u_physmag": boolean,
	"e_physmag": boolean,
   	"u_damagemod": "string with expression inside"-or-float/int,
        "e_damagemod": "string with expression inside"-or-float/int,
	"u_stat_target": "string",
	"e_stat_target": "string",
 	"u_stat_targetmod": "string with expression inside"-or-float/int,
  	"e_stat_targetmod": "string with expression inside"-or-float/int,
  	"expmod_u": int,
	"wexpmod_u": int,
	"custom_string": "string",
        "attack_multiplier": int,
	"children_skills": [array with {objects} inside]
}
```
But it's a little more specific than that. Let's break it down. Something important to note is that for all skills, anything with a name containing **u_ , _u, or U** applies to the skill **user**, and anything with a name containing **e_ , _e, or E** applies to the skill user's **enemy**.

# Conditional keys
"triggertime" to "rngmod" are _conditional_ parameters for a skill- the values of these keys are what the skills system checks against to determine if the skill even executes in the first place.

### triggertime
_Values -_ `"before", "during", "after", "command", "any", "staff", "turn"`

Triggertime determines when in one round of battle your skill activates. If it's `before`, it's likely a skill like [Darting Blow](http://fireemblem.wikia.com/wiki/Darting_Blow) or [Countermagic](http://fireemblem.wikia.com/wiki/Countermagic), and works hand-in-hand with some condition that needs to be checked before battle begins. If it's `during`, it's likely a battle skill like [Sol](http://fireemblem.wikia.com/wiki/Sol_(Skill)), [Luna](http://fireemblem.wikia.com/wiki/Luna_(Skill)), or [Astra](http://fireemblem.wikia.com/wiki/Astra_(Skill))- something that changes the tide of battle during one round of combat. If it's `after`, it's likely a skill like [Grisly Wound](http://fireemblem.wikia.com/wiki/Grisly_Wound) or [Seal Resistance](http://fireemblem.wikia.com/wiki/Seal_Resistance), something with effects that only apply after combat has concluded between the two units. If it's `command`, it's a skill like  [Rally Luck](https://github.com/missing-q/emblem20/wiki/Skills:-Default-Package#rally-luck), and as the title implies, can be activated on command as the unit's action for that turn with the Skill macro script. `Any` means that it's probably a child skill of some sort, like Sol and Luna within the [Aether](http://fireemblem.wikia.com/wiki/Aether) skill. `Turn` means that it's a skill that activates at the beginning of the turn, like Camaraderie or Better Odds. If it's `staff`, it's a skill that only triggers when the user uses a staff, like Live to Serve.

### u_wepreq, e_wepreq
_Values -_ `"Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods" (List may vary based on package)`

U_wepreq and e_wepreq determine what user or enemy weapons are able to trigger the skill. They act as lists of weapons that can trigger the skill, so most of the time, they'll be arrays containing all of the possible weapon types for your respective package. If you want the skill to be triggered only when the enemy or user uses any number of specific weapon types, simply omit the weapon types you don't want.

### whotriggered
_Values -_ `"attacker", "defender", "either"`

Whotriggered is a conditional key that the system checks against to see what unit is triggering the skill. Look for language like "when _user triggers_ the battle", or "when _enemy triggers_ the battle", which correspond to the values of `attacker` and `defender`, respectively. If the skill description contains neither of those, it's probably either, which is guaranteed to pass in every situation.

### u_physmagcond, e_physmagcond
_Values -_ `"Physical", "Magical", false`

U_physmagcond and e_physmagcond check for if either unit's attack is physical or magical (false if there is no check in the first place). If it's _not_ false, then it checks if the given unit's damage type is the same as the provided parameter, and if not, the skill won't activate. Skills like [Countermagic](http://fireemblem.wikia.com/wiki/Countermagic) make use of the u/e_physmagcond checks.

### killcond
_Values -_ `true, false`

Killcond checks to see if the enemy is defeated when battle has concluded. Think -taker skills like [Speedtaker](http://fireemblem.wikia.com/wiki/Speedtaker) or [Strengthtaker](http://fireemblem.wikia.com/wiki/Strengthtaker). Because it checks to see if the enemy is defeated when the battle has concluded, the triggertime for skills where this condition is true will _always_ be `"after"`.

### customcond, turncond
_Values -_ `"expression" or "none"` & `"expression" or "none"`

_Expression Variables_ - `HP_StatU, HP_StatE, Str_StatU, Str_StatE, Mag_StatU, Mag_StatE, Skl_StatU, Skl_StatE, Spd_StatU, Spd_StatE, Lck_StatU, Lck_StatE, Def_StatU, Def_StatE, Res_StatU, Res_StatE , PhysmagU, PhysmagE, PhysmaginvU, PhysmaginvE, Dmg_U, Dmg_E` & `n`

_Expression Functions_ - `ManhDist(token1, token2)`

Customcond is a custom condition that means the skill activates only when the given expression evaluates as true. This means that you can put pretty much any valid expression in here and it'll work! Let's break down a more complex customcond- in this case, [Camaraderie's](https://github.com/missing-q/emblem20/wiki/Skills:-Default-Package#camaraderie) to show just what you can do.

When you first look at the customcond, it can be a bit of a doozy. 

`"customcond": "let tokenInRadius = filterObjs(function(token) {if ((token.get('type') !== 'graphic' || token.get('subtype') !== 'token' || token.get('represents') == '') || ManhDist(Usertoken,token) > 2 || getAttrByName(token.get('represents'), 'all') !=  getAttrByName(Usertoken.get('represents'), 'all') || token.get('represents') == Usertoken.get('represents')) return false;else return true;});log(tokenInRadius.length); tokenInRadius.length !== 0",`

Pretty long, right? Something important to keep in mind is that it doesn't matter how many extraneous lines of code you have as long as the overall thing evaluates as true. Let's take it step by step.

`let tokenInRadius = filterObjs(function(token) {...})` declares what is essentially an array of values, and the Roll20 API function [filterObjs](https://wiki.roll20.net/API:Function_documentation#filterObjs) gets those values by testing all the Roll20 objects that pass the test- that is, satisfy the internal parameters.

`if (...){ return false; else return true} ` just checks the objects against the given internal expression, and only returns true if the object satisfies all of the internal conditions.

`(token.get('type') !== 'graphic' || token.get('subtype') !== 'token' ||...` test to see if the object is a graphic and more specifically, a token, and returns false if neither is the case. `token.get('represents') == '')` checks if the token is linked to a character, and does the same.

`ManhDist(Usertoken,token) > 2` uses the ManhDist function, which takes two functions as an argument- in this case, the skill User's token and the object token we're testing against. ManhDist returns the [Manhattan Distance](https://en.wikipedia.org/wiki/Manhattan_distance) between tokens (the kind of distance Fire Emblem uses!) as an integer. In this case, it checks to see if the distance between the tokens is greater than 2 tiles, & returns false if it does.

`getAttrByName(token.get('represents'), 'all') !=  getAttrByName(Usertoken.get('represents'), 'all')` is the condition that actually checks to see if the token and the skill user are of the same allegiance- in other words, if they're allies. It uses the Roll20 function [getAttrByName](https://wiki.roll20.net/API:Function_documentation#getAttrByName) to get the raw string value of the "all" or allegiance attribute. If they're not the same, then it returns false.

`token.get('represents') == Usertoken.get('represents')` just checks to make sure that the skill user isn't being counted as fulfilling the above parameters, which they probably would without this check.

Finally, `tokenInRadius.length !== 0` gets the length of the returned array, and makes sure that at least one unit fulfills the above criteria- in other words, if there's a valid unit of the same allegiance within a radius of two tiles. And there you have it!

Like customcond, turncond still takes an expression as an argument, but its only variable is `n`, which is the current number of turns in the turn counter. Skills like [Lucky Seven](http://fireemblem.wikia.com/wiki/Lucky_Seven) or [Better Odds](https://github.com/missing-q/emblem20/wiki/Skills:-Default-Package#better-odds) make use of the turncond parameter.

### rng & rngmod
_Values -_ ` "Skill", "Luck", "none"` & `any real number`

Rng and rngmod work in tandem to provide a final RNG threshold for skills that activate based on random chance. If your skill makes use of rng and rngmod, it's likely a battle skill like [Rend Heaven](http://fireemblem.wikia.com/wiki/Rend_Heaven) or [Lethality](http://fireemblem.wikia.com/wiki/Lethality). Rng's values determine if the skill is an RNG skill in the first place (if not, then it should be `"none"`), and if so, then what stat it bases its value off of- Skill or Luck. Rngmod is the multiplier for RNG, and can be any real number, with the final RNG threshold being rng * rngmod. If the random number rolled is lower than the threshold, the skill executes.

# Descriptive keys
"radius" to "children-skills" are what actually tell the system what the skill _does_- what effects it has on different units. The _variables_ provided underneath some skills are the variables you can use in expressions when appropriate and when the parameter specifications ask for one. 

Note that any and all expressions _must_ be contained within strings, due to the limitations of JSON and internal operations in the skills system. All expression variables get the raw numeric _total_ values of their respective stat, not the buff/debuff or personal values. All stat variables get the buff/debuff column of their stat as objects in order to perform whatever operations are specified by the skill.

**In essence: Stat and expression variables are completely incompatible datatypes; please do not try to mix them or use one in the other.** This shouldn't be too much of an issue, but it's something I wanted to note. 

### radius & radius_effect
_Values -_ `0 or any positive integer` & `"none" or "[ stat variable , expression]"`

_Stat Variables -_ `HPcurrC, StrC, MagC, SklC, SpdC, LckC, DefC, ResC, HitC, CritC, AvoC, DdgC`

_Expression Variables -_ `HPcurrStat, StrStat, MagStat, SklStat, SpdStat, LckStat, DefStat, ResStat, HitStat, CritStat, AvoStat, DdgStat`

Radius and radius_effect are fairly self-explanatory- any skills that apply effects to other units within a given radius make use of these parameters. A couple things to note:
* Due to the lack of pre-programmed unit allegiances, radius_effect applies to _all_ units within the given radius, slightly changing the effects of the skill. This may be subject to change in the future, but it's unlikely to, given the amount of work that would go into doing so. 
* Because of how the system assesses which units are within the radius and how the effects are applied, there may be some significant lag if there are many units in a campaign or within an active radius.
* Radius_effect[0], the stat variable, tells the system **what stat** should be affected by the radius, while radius_effect[1], the expression, tells the system **how** that stat should be affected.
* Just to clarify, radius uses the same [Manhattan Distance](https://en.wikipedia.org/wiki/Taxicab_geometry) system as the rest of FE. Any skills calling for "all adjacent units" should have a radius of 1.

### u_hitmod, e_hitmod, u_critmod, e_critmod, u_avomod, e_avomod, u_ddgmod, e_ddgmod
_Values -_ `any real number`

These modify hit, crit, avoid, and dodge (sometimes called critical avoid) for both the skill user and the opposing unit. Not much to talk about here.

### u_physmag, e_physmag
_Values -_ `false`

These are legacy parameters that don't actually do anything, I believe, but just to be safe, keep their value at false.

### u_damagemod, e_damagemod, u_healfactor, e_healfactor
_Values -_ `"expression"`

_Expression Variables_- `HP_StatU, HP_StatE, Str_StatU, Str_StatE, Mag_StatU, Mag_StatE, Skl_StatU, Skl_StatE, Spd_StatU, Spd_StatE, Lck_StatU, Lck_StatE, Def_StatU, Def_StatE, Res_StatU, Res_StatE , PhysmagU, PhysmagE, PhysmaginvU, PhysmaginvE, Dmg_U, Dmg_E`

Damagemod and healfactor modify how much damage the attack does and if/how much HP gets restored for both parties, respectively. There's a lot you can do with the variables you're given; have fun! Some quick notes on those as well:
* PhysmagU and PhysmagE return the raw numeric value of the respective unit's Strength or Magical stat, based on their attack type.
* PhysmaginvU and PhysmaginvE return the raw numeric value of the inverse stat of their respective unit's attack type- Strength if it's a magical attack, Magic if it's a physical attack.

### u_stat_target, e_stat_target & u_stat_targetmod, e_stat_targetmod
_Values -_ `"stat variable"` & `"expression" or any real number`

_Stat Variables -_ `CurrHPU, CurrHPE, StrU, StrE, MagU, MagE, SklU, SklE, SpdU, SpdE, LckU, LckE, DefU, DefE, ResU, ResE`

_Expression Variables_- `HP_CurrU, HP_CurrE, HP_StatU, HP_StatE, Str_StatU, Str_StatE, Mag_StatU, Mag_StatE, Skl_StatU, Skl_StatE, Spd_StatU, Spd_StatE, Lck_StatU, Lck_StatE, Def_StatU, Def_StatE, Res_StatU, Res_StatE , PhysmagU, PhysmagE, PhysmaginvU, PhysmaginvE`

U_stat_target, e_stat_target, u_stat_targetmod, and e_stat_targetmod are for single-target stat modifiers (think skills like [Seal Resistance](http://fireemblem.wikia.com/wiki/Seal_Resistance)). U_stat_targetmod and e_stat_targetmod can be either any real number or any expression (with plenty of expression variables to use this time as well). Have fun!

### expmod_u, wexpmod_u
_Values -_ `Any positive integer`

Expmod_u and wexpmod_u modify the amount of experience or weapon experience the user gets from battle. By default, these should be 1, as it multiplies the already calculated exp values by the given parameter. 

### attack_multiplier
_Values -_ `0 or any positive integer`

Attack_multiplier is for skills like [Astra](http://fireemblem.wikia.com/wiki/Astra_(Skill)) that allow the user to attack more times than is normally possible within one round of combat. 

### children_skills
_Values -_ `[any number of skill objects]`

Children_skills is for skills like [Aether](http://fireemblem.wikia.com/wiki/Aether) that call other skills (Sol and Luna, in this case). Note that typically, regardless of what the skill's triggertime value is, as a child skill, it should always be `any`. 

## Other notes

* Making command, staff, and turn-trigger skills specifically is different than making a normal skill. For command and staff skills, things such as `u_damagemod` or `killcond` will just be ignored by the system, since it triggers _outside of a combative context_. Additionally, for staff skills, healmod_e directly modifies the amount that the staff heals, and staff skills _only_ trigger when using a healing staff. For turn-trigger skills, all parameters pertaining to the _enemy_ unit will be ignored (anything like paramE or e_param), because turn-trigger skills only apply to the skill owner.
* For parsing expressions inside strings, Emblem20 uses the [eval()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval) function. Typically, using eval() is considered a very big no-no, as it allows for potential arbitrary code execution from outside parties using malicious attacks. However, given the fact that Roll20's API executes within a sandbox instead of a browser context, I feel relatively safe using eval(). I also _have_ to use eval in order to afford the skills system the freedom to store custom expressions inside a JSON object, which allows me to make skills I wouldn't otherwise be able to do. Still, be careful of what you're doing in string-expressions! Emblem20 is not responsible for any malicious code that may be run using this feature.

***

If there are other any questions, suggestions, etc. that you might have, contact me at missing.qqq@gmail.com or on Discord as Missing#1979.