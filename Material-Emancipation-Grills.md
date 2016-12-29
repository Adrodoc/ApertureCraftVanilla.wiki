A Material Emancipation Grill is used to restrict the use of portals and cubes.

# Portals
When a player walks through a Material Emancipation Grill all portals for wich he has a portal gun in his inventory will be deleted. If for instance the player only has a blue and an orange portal gun in his inventory while walking through a Material Emancipation Grill, both the blue and orange portal will be deleted, while the purple and red one remain.

# Cubes
All Weighted Storage Cubes and Discouragement Redirection Cubes that touch a Material Emancipation Grill are deleted immediately.

# Spawning
To spawn a Material Emancipation Grill you can use this command:
```groovy
/summon area_effect_cloud ~ ~ ~ {CustomName:ACV_MEG,Duration:2147483647,Passengers:[{id:creeper,CustomName:ACV_MEG,powered:1,ActiveEffects:[{Amplifier:1,Duration:1000000,Id:14,ShowParticles:0b}],PersistenceRequired:1,Invulnerable:1,NoAI:1}]}
```

To delete the Material Emancipation Grills next you, you can use this command:
```groovy
/kill @e[name=ACV_MEG,r=1]
```

![Material Emancipation Grill](http://i.imgur.com/yK7LXfK.png)
