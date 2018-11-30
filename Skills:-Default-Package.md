
Mostly Awakening/Fates skills in here, plus a handful of custom ones (as is per this package), though all of the skills relating to Pair-up have been deleted (because that feature's not coming anytime soon). Just Ctrl-F to find the skill that you're looking for.

**As always, remember to copy _all_ of the text for the skill, or it won't work!**

## Class Skills
### Null

_This skill executes always and does nothing. This is just for my own reference when making new skills! :o_
```
{
        "name": "null",
	"triggertime": "any",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Skill +2:

_+2 to user's personal Skill stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```

### Prescience

_When user triggers the battle, +15 hit and avoid._
```
{
        "name": "Prescience",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 15,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 15,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Prescient Victory

_When user triggers the battle, damage +4._
```
{
        "name": "Prescient Victory",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "4",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Potent Potion:

_Increases the effects of restoration and stat boosting items by 1.5._
```
No skill text for this skill. :(
```

### Quick Salve:

_After consuming HP-restorative or stat boosting items, user can perform another action._
```
No skill text for this skill. :(
```

### Discipline:

_Doubles the amount of Weapon EXP gained by the user._
```
{
        "name": "Discipline",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 2,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Shelter:

_Shield an ally from all attacks this turn and take damage in their stead. The shielded ally cannot move or attack._
```
No skill text for this skill. :( 
Apply its effects manually by moving the Sheltering unit's token on top and to the front of the shielded unit. 
(Shielded unit is still affected by AOE damage, so this isn't a foolproof option for now. Sorry!)
```

### Outdoor Fighter:

_Increases Avoid and Hit by 10 when battling on outdoor maps._
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Avoid + 10, Hit + 10
```

### Elbow Room:

_When user fights in terrain with no terrain effects, damage +3 during battles._
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Damage + 3
```

### Miracle:

_Allows the unit to survive with 1 HP when attacked with a fatal strike. The chance is (Luck%) if HP>1._
```
{
        "name": "Miracle",
	"triggertime": "during-d",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "((HP_CurrU > 1) && (HP_CurrU - Dmg_E <= 0))",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "Luck",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": "0 - (HP_CurrU - Dmg_E) + 1 ",
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Healtouch:

_When the user is healing an ally, an extra 5 HP will be restored for that unit._
```
{
        "name": "Healtouch",
	"triggertime": "staff",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 5,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Rally Luck:

_Increase the Luck of all allies within a 3 tile radius by 8 points for one turn._
```
{
        "name": "Rally-Luck",
	"triggertime": "command",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "ally",
        "rng": "none",
        "rngmod": 0,
	"radius": 3,
	"radius_effect": "[8]",
	"radius_target": "[LckC]",
	"radius_counter": "[1]",
	"radius_allegiance": "ally",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 0,
	"wexpmod_u": 0,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Hex:

_Avoid -15 to all adjacent enemies.*_
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Avoid -15 to all adjacent enemy units. (I suggest using an aura for this one)
```

### Anathema:

_Avoid and Dodge -10 to all enemies within a 3 tile radius.* **_
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Avoid -10, Dodge -10 to all enemies within a 3 tile radius. (I suggest using an aura for this one)
```

### Malefic Aura:

_Enemies within a 2 tile radius receive 2 extra damage from magical attacks.* **_
```
{
        "name": "Malefic Aura",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": "Magical",
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "ManhDist(Usertoken, Enemtoken) <= 2",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "2",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### HP +5:

_+5 to user's personal HP stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```

### Despoil:

_When the user defeats an enemy on their turn, they have a chance of obtaining a Gold Bar. (Luck%)_
```
{
        "name": "Despoil",
	"triggertime": "after",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": true,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "Luck",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "Despoil activated! Red gem obtained!",
        "attack_multiplier": 0,
	"children_skills": []
}
```
_(Note: The Red Gem will still have to be manually added to the character sheet)_

### Zeal:

_Increases the user's Crit by 5._
```
No skill text for this skill. :( Apply its effects manually with the stat modifier macro command.
```

### Strength +2:

_+2 to user's personal HP stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```

### Camaraderie

_Recover 10% HP at the beginning of a turn if there are allies within a 2 tile radius._
```
{
        "name": "Camaraderie",
	"triggertime": "turn",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "let tokenInRadius = filterObjs(function(token) {if ((token.get('type') !== 'graphic' || token.get('subtype') !== 'token' || token.get('represents') == '') || ManhDist(Usertoken,token) > 2 || getAttrByName(token.get('represents'), 'all') !=  getAttrByName(Usertoken.get('represents'), 'all') || token.get('represents') == Usertoken.get('represents')) return false;else return true;});log(tokenInRadius.length); tokenInRadius.length !== 0",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": "HP_StatU * .1 ",
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Better Odds

_Recover 40% HP at the beginning of odd-numbered turns._
```
{
        "name": "Better Odds",
	"triggertime": "turn",
 	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "(n%2 == 1)",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": "HP_StatU * .4 ",
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Evenhanded

_Increases user's damage output by 4 on even-numbered turns._
```
{
        "name": "Evenhanded",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "n % 2 == 0",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "4",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Beastbane:

_Deals effective damage to Beast units._

```
No skill text for this skill. :( The system will apply the effects automatically, so just 
make an empty skill on your character sheet.
```

### Defense +2:

_+2 to user's personal Defense stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```

### Indoor Fighter:

_Increases Avoid and Hit by 10 when battling on indoor maps._
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Avoid + 10, Hit + 10
```

### Adept

_Upon triggering, gives unit the Brave effect (Skill %)_
```
{
        "name": "Adept",
	"triggertime": "during-a",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 1,
	"children_skills": []
}
```

### Charm:

_All units within a 3 tile radius receive a +5 bonus to Damage and Avoid from the user.*_
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Damage + 5, Avoid + 5 to all units within a 3 tile radius. (I suggest using an aura for this one)
```

### Magic +2:

_+2 to user's personal Magic stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```

### Focus:

_Critical +10 when no allies are within a 3 tile radius._
```
{
        "name": "Focus",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "let tokenInRadius = filterObjs(function(token) {if ((token.get('type') !== 'graphic' || token.get('subtype') !== 'token' || token.get('represents') == '') || ManhDist(Usertoken,token) > 3 || getAttrByName(token.get('represents'), 'all') !=  getAttrByName(Usertoken.get('represents'), 'all') || token.get('represents') == Usertoken.get('represents')) return false;else return true;});log(tokenInRadius.length); tokenInRadius.length == 0",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 10,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Future Sight

_When user triggers the battle, chance of gaining double experience when user defeats the enemy (Luck%)_
```
{
        "name": "Future Sight",
	"triggertime": "after",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": true,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 2,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Good Fortune

_At the beginning of the user's turn, chance of recovering 20% of their total HP (Luck%)_
```
{
        "name": "Good Fortune",
	"triggertime": "turn",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Luck",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": "HP_StatU * .2",
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Patience

_When the enemy triggers the battle, +10 hit and avoid._
```
{
        "name": "Patience",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "defender",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 10,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 10,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Patient Assurance

_When the enemy triggers the battle, damage + 3. _
```
{
        "name": "Patient Assurance",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "defender",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "3",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Avoid +10:

_Increases Avoid by 10._
```
No skill text for this skill. :( 
Apply its effects manually by using the stat modifier macro command:
Avoid + 10
```

### Duelist's Blow

_When the user triggers the battle, avoid + 30._
```
{
        "name": "Duelist's Blow",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 30,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Vantage:

_When the user's HP is reduced to below half, they will always be able to attack first during the enemy's turn._
```
This skill uses features or parameters that have not yet been added to the API script/skills system. Sorry! :(
Missing feature/parameter: Dynamic turns in battle, atkfirst parameter
```

### Locktouch

_Unit can open doors and chests without the use of a key. Always succeeds and does not require a Disable Device check._
```
{
        "name": "Locktouch",
	"triggertime": "command",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "Locktouch activated! Door/chest unlocked!",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Poison Strike

_When the user triggers the battle, enemy loses 20% of their current HP after the battle._
```
{
        "name": "Poison Strike",
	"triggertime": "after",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "[CurrHPE]",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "[HP_StatE * -.2]",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "[1]",
   	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Dance

_Refreshes a selected adjacent unit, letting them act again._
```
{
        "name": "Dance",
	"triggertime": "command",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "parseInt(ManhDist(selectedToken, targetToken)) == 1",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "Dance activated! Unit refreshed!",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Rally Spectrum

_All stats +2 to all allies within a 4 tile radius for one Turn when the Rally command is used._

```
{
        "name": "Rally-Spectrum",
	"triggertime": "command",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "ally",
        "rng": "none",
        "rngmod": 0,
	"radius": 4,
	"radius_effect": "[2,2,2,2,2,2,2,2]",
	"radius_target": "[HPC, StrC, MagC, SklC, SpdC, LckC, DefC, ResC]",
	"radius_counter": "[1,1,1,1,1,1,1,1]",
	"radius_allegiance": "ally",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 0,
	"wexpmod_u": 0,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Aether

_2 consecutive hits; the first one uses Sol and the second one uses Luna._

```
{
        "name": "Aether",
	"triggertime": "during-a",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 0.5,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": [{"name":"Sol","triggertime":"any","u_wepreq":["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","AnimaMagic","LightMagic","DarkMagic","Stones/Other","Staves/Rods"],"e_wepreq":["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","AnimaMagic","LightMagic","DarkMagic","Stones/Other","Staves/Rods"],"whotriggered":"attacker","u_physmagcond":false,"e_physmagcond":false,"killcond":false,"customcond":"none","turncond":"none","rng":"none","rngmod":0,"radius":0,"radius_effect":"none","radius_target":"none","radius_counter": "none","radius_allegiance":"none","u_healfactor":".5*Math.min(Dmg_U,HP_CurrE)","e_healfactor":0,"u_hitmod":0,"e_hitmod":0,"u_critmod":0,"e_critmod":0,"u_avomod":0,"e_avomod":0,"u_ddgmod":0,"e_ddgmod":0,"u_physmag":false,"e_physmag":false,"u_damagemod":"0","e_damagemod":"0","u_stat_target":"none","e_stat_target":"none","u_stat_targetmod":"0","e_stat_targetmod":"0","u_stat_targetcounter": "none","e_stat_targetcounter":"none","expmod_u":1,"wexpmod_u":1,"custom_string":"","attack_multiplier":1,"children_skills":[]},{"name":"Luna","triggertime":"any","u_wepreq":["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","AnimaMagic","LightMagic","DarkMagic","Stones/Other","Staves/Rods"],"e_wepreq":["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","AnimaMagic","LightMagic","DarkMagic","Stones/Other","Staves/Rods"],"whotriggered":"attacker","u_physmagcond":false,"e_physmagcond":false,"killcond":false,"customcond":"none","turncond":"none","allegiance_cond":"none","rng":"none","rngmod":"0","radius_effect":"none","radius_target":"none","radius_counter":"none","radius_allegiance":"none","u_healfactor":"0","e_healfactor":0,"u_hitmod":0,"e_hitmod":0,"u_critmod":0,"e_critmod":0,"u_avomod":0,"e_avomod":0,"u_ddgmod":0,"e_ddgmod":0,"u_physmag":false,"u_damagemod":"0.5*Dmg_U","e_damagemod":"0","u_stat_target":"none","e_stat_target":"none","u_stat_targetmod":"0","e_stat_targetmod":"0","u_stat_targetcounter":"none","e_stat_targetcounter":"none","expmod_u":1,"wexpmod_u":1,"custom_string":"","attack_multiplier":1,"children_skills":[]}]
}
```

### Sol

_Restores HP equal to half the amount of damage done to the enemy._
```
{
        "name": "Sol",
	"triggertime": "during-a",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": ".5*Math.min(Dmg_U,HP_CurrE)",
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Luna

_Damage is treated as if the enemy's defense/resistance was halved._
```
{
        "name": "Luna",
	"triggertime": "during-a",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "attacker",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0.5*Dmg_U",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Astra

_Allows user to perform five consecutive attacks with halved damage._

```
{
        "name": "Astra",
        "triggertime": "during-a",
        "u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
        "e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
        "whotriggered": "attacker",
        "u_physmagcond": false,
        "e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "allegiance_cond": "none",
        "rng": "Skill",
        "rngmod": "0.5",
        "radius" : 0,
        "radius_effect": "none",
        "radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
        "e_healfactor": 0,
        "u_hitmod": 0,
        "e_hitmod": 0,
        "u_critmod": 0,
        "e_critmod": 0,
        "u_avomod": 0,
        "e_avomod": 0,
        "u_ddgmod": 0,
        "e_ddgmod": 0,
        "u_physmag": false,
        "u_physmag": false,
        "u_damagemod": "-.5 * Dmg_U",
        "e_damagemod": "0",
        "u_stat_target": "none",
        "e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
        "expmod_u": 1,
        "wexpmod_u": 1,
        "custom_string": "",
        "attack_multiplier": 5,
        "children_skills": []
}
```

### Seal Defense

_After combat, reduces enemy's Defense stat by 6._

```
{
        "name": "Seal Defense",
        "triggertime": "after",
        "u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
        "e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
        "whotriggered": "either",
        "u_physmagcond": false,
        "e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "none",
        "rngmod": 0,
        "radius": 0,
        "radius_effect": "none",
        "radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
        "e_healfactor": 0,
        "u_hitmod": 0,
        "e_hitmod": 0,
        "u_critmod": 0,
        "e_critmod": 0,
        "u_avomod": 0,
        "e_avomod": 0,
        "u_ddgmod": 0,
        "e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
        "u_damagemod": "0",
        "e_damagemod": "0",
        "u_stat_target": "none",
        "e_stat_target": "[DefE]",
        "u_stat_targetmod": "0",
        "e_stat_targetmod": "[-6]",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "[1]",
        "expmod_u": 1,
        "wexpmod_u": 1,
        "custom_string": "",
        "attack_multiplier": 0,
        "children_skills": []
}
```

### Aegis

_Halves damage if the enemy is wielding a firearm, a bow, or any type of magic. (Skill%)_

```
{
        "name": "Aegis",
	"triggertime": "during-d",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Bow/Yumi", "Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 1,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "-0.5 * Dmg_E",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",,
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```

### Pavise 

_Halves damage if enemy is wielding a sword, axe, lance, dagger, or stone/other weapon. (Skill%)_

```
{
        "name": "Pavise",
	"triggertime": "during-d",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Dagger/Shurik.","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"u_physmagcond": false,
 	"e_physmagcond": false,
        "killcond": false,
        "customcond": "none",
        "turncond": "none",
        "rng": "Skill",
        "rngmod": 100,
	"radius": 0,
	"radius_effect": "none",
	"radius_target": "none",
	"radius_counter": "none",
	"radius_allegiance": "none",
        "u_healfactor": 0,
	"e_healfactor": 0,
	"u_hitmod": 0,
	"e_hitmod": 0,
	"u_critmod": 0,
	"e_critmod": 0,
	"u_avomod": 0,
	"e_avomod": 0,
	"u_ddgmod": 0,
	"e_ddgmod": 0,
        "u_physmag": false,
        "e_physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "-0.5 * Dmg_E",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": "0",
	"u_stat_targetcounter": "none",
	"e_stat_targetcounter": "none",
  	"expmod_u": 1,
	"wexpmod_u": 1,
	"custom_string": "",
        "attack_multiplier": 0,
	"children_skills": []
}
```
***
*These skills can be classified as 'aura'-trigger skills. I'm not satisfied with their current implementation, but I have yet to figure out a way to implement this without significantly slowing the game down by checking for them every single time a token moves.

**These skills don't work exactly as stated in their descriptions due to a lack of allegiance checking. This is a feature I plan to add in upcoming updates, upon which I'll change their skilltext to match.