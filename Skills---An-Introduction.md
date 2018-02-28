Skills in Emblem20 can by added by copying the proper text for each skill into the "Attributes and Abilities" section of the character sheet. From a technical perspective, skills are JSON objects composed of different parameters that inform its behaviors to the system, though this isn't something you should be concerned about unless you're interested in making your own custom skills- in which case, check out the relevant page. (To be added).
Skills generally look something like this:

**Speedtaker:**
`{
	"triggertime": "after",
	"u_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"e_wepreq": ["Sword/Katana","Lance/Nagin.","Axe/Club","Bow/Yumi","Dagger/Shurik.","Firearm/Taneg.","Anima Magic","Light Magic","Dark Magic","Stones/Other","Staves/Rods"],
	"whotriggered": "either",
	"radius_effect": "none",
	"physmagcond": false,
        "killcond": true,
        "rng": "any",
        "rngmod": "none",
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
   	"u_damagemod": "0",
        "e_damagemod": "0",
	"u_stat_target": "Spd",
	"e_stat_target": "none",
	"u_stat_targetmod": "2",
	"e_stat_targetmod": 0,
	"children_skills": []
}`
This skill only activates after battle and when an enemy is killed, and adds +2 Spd everytime it occurs. Note the relevant keys:
