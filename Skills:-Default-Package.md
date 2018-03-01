# Default Package/Homebrew Skills
Mostly Awakening/Fates skills in here, plus a handful of custom ones (as is per this package), though all of the skills relating to Pair-up have been deleted.

**As always, remember to copy _all_ of the text for the skill, or it won't work!**

## Class Skills
**Skill +2:**

_+2 to user's personal Skill stat._
```
No skill text for this skill. :( Apply its effects manually on your character sheet.
```
**Prescience**

_When user triggers the battle, +15 hit and avoid._
```
{
        "name": "Prescience",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "user",
	"radius_effect": "none",
	"physmagcond": false,
        "killcond": false,
        "rng": "none",
        "rngmod": 0,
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
	"physmag": false,
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": 0,
	"children_skills": []
}
```
**Prescient Victory**

_When user triggers the battle, damage +4._
```
{
        "name": "Prescient Victory",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "user",
	"radius_effect": "none",
	"physmagcond": false,
        "killcond": false,
        "rng": "none",
        "rngmod": 0,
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
	"physmag": false,
   	"u_damagemod": "4",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": 0,
	"children_skills": []
}
```
**Prescient Victory**

_When user triggers the battle, damage +4._
```
{
        "name": "Prescient Victory",
	"triggertime": "before",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "user",
	"radius_effect": "none",
	"physmagcond": false,
        "killcond": false,
        "rng": "none",
        "rngmod": 0,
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
	"physmag": false,
   	"u_damagemod": "4",
        "e_damagemod": "0",
	"u_stat_target": "none",
	"e_stat_target": "none",
 	"u_stat_targetmod": "0",
  	"e_stat_targetmod": 0,
	"children_skills": []
}
```
**Potent Potion:**

_Increases the effects of restoration and stat boosting items by 1.5._
```
No skill text for this skill. :(
```
**Quick Salve:**

_After consuming HP-restorative or stat boosting items, user can perform another action._
```
No skill text for this skill. :(
```