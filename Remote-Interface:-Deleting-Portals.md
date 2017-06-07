There are two ways to delete portals via the Remote Interface.

# Delete all Portals
To delete all portals at once you can start the process `ACV_remote_deleteAllPortals` by using this command:
```groovy
/execute @e[name=ACV_remote_deleteAllPortals] ~ ~ ~ setblock ~ ~ ~ redstone_block
```

# Delete some Portals
If you want to specify wich portals to delete you can use the process `ACV_remote_deletePortals`.
You need to summon an entity with the name `ACV_remote_deletePortals_PARAM` for each color you want to delete and tag the entity with one of:
* ACV_Blue
* ACV_Orange
* ACV_Purple
* ACV_Red

Note that it is important to use multiple entities if you want to delete multiple portals. You can't use one entity with multiple tags. The location of the param entities is irrelevant. Although not required it is a good idea to use an entity that is not affected by gravity, for instance an area effect cloud.

These three commands can be used to delete the blue and orange portal:
```groovy
/summon area_effect_cloud ~ ~ ~ {CustomName:"ACV_remote_deletePortals_PARAM",Tags:["ACV_Blue"],Duration:2147483647}
/summon area_effect_cloud ~ ~ ~ {CustomName:"ACV_remote_deletePortals_PARAM",Tags:["ACV_Orange"],Duration:2147483647}
/execute @e[name=ACV_remote_deletePortals] ~ ~ ~ setblock ~ ~ ~ redstone_block
```
