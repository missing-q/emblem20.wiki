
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
        "rng": "string",
        "rngmod": float-or-int,
        "radius": int,
	"radius_effect": "string with [array] inside",
   	"u_healfactor": float-or-int,
	"e_healfactor": float-or-int,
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
   	"u_damagemod": "string with expression inside",
        "e_damagemod": "string with expression inside",
	"u_stat_target": "string",
	"e_stat_target": "string",
 	"u_stat_targetmod": "string with expression inside" or float/int,
  	"e_stat_targetmod": "string with expression inside" or float/int,
	"children_skills": [array]
}
```
But it's a little more specific than that. Let's break it down.

## Conditional keys
"triggertime" to "rngmod" are _conditional_ parameters for a skill- the values of these keys are what the skills system checks against to determine if the skill even executes in the first place.

### triggertime
_Values -_ `"before", "during", "after", "command", "any"`

Triggertime determines when in one round of battle your skill activates. If it's _before_, it's likely a skill like [Darting Blow](http://fireemblem.wikia.com/wiki/Darting_Blow) or [Countermagic](http://fireemblem.wikia.com/wiki/Countermagic), and works hand-in-hand with some condition that needs to be checked before battle begins. If it's _during_, it's likely a battle skill like [Sol](http://fireemblem.wikia.com/wiki/Sol_(Skill)), [Luna](http://fireemblem.wikia.com/wiki/Luna_(Skill)), or [Astra](http://fireemblem.wikia.com/wiki/Astra_(Skill))- something that changes the tide of battle during one round of combat. If it's _after_, it's likely a skill like [Grisly Wound](http://fireemblem.wikia.com/wiki/Grisly_Wound) or [Seal Resistance](http://fireemblem.wikia.com/wiki/Seal_Resistance), something with effects that only apply after combat has concluded between the two units. If it's _command_, it's a skill like  [Rally Luck](http://fireemblem.wikia.com/wiki/Rally_Luck), and as the title implies, can be activated on command as the unit's action for that turn with the Skill macro script. _Any_ means that it's probably a child skill of some sort, like Sol and Luna within the [Aether](https://fireemblemwiki.org/wiki/Aether) skill.

### u_wepreq, e_wepreq
_Values -_ `"Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods" (List may vary based on package)`

U_wepreq and e_wepreq determine what user or enemy weapons are able to trigger the skill. They act as lists of weapons that can trigger the skill, so most of the time, they'll be arrays containing all of the possible weapon types for your respective package. If you want the skill to be triggered only when the enemy or user uses any number of specific weapon types, simply omit the weapon types you don't want.

### whotriggered
_Values -_ `"attacker", "defender", "either"`

Whotriggered is a conditional key that the system checks against to see what unit is triggering the skill. Look for language like "when _user triggers_ the battle", or "when _enemy triggers_ the battle", which correspond to the values of `attacker` and `defender`, respectively. If the skill description contains neither of those, it's probably either, which is guaranteed to pass in every situation.

### u_physmagcond, e_physmagcond
_Values -_ `"Physical", "Magical", false`

U_physmagcond and e_physmagcond check for if either unit's attack is physical or magical (false if there is no check in the first place).