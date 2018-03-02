# Making Custom Skills
This guide assumes you have some basic programming knowledge, as that is necessary to make custom skills- if you don't, I suggest you check out [Mozilla's guide to Javascript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps), as that should give you all the knowledge you need.
Skills are laid out in this format:
```
{
        "name": "string",
	"triggertime": "string",
	"u_wepreq": [array],
	"e_wepreq": [array],
	"whotriggered": "string",
	"radius_effect": "string",
	"physmagcond": boolean,
        "killcond": boolean,
        "rng": "string",
        "rngmod": float-or-int,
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
	"physmag": boolean,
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