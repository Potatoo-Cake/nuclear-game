# Technical stuff  

probably data driven with json like:  
```json
{
    "missile": 
    {
        "missileID": "testMissile",
        "speed": 1,
        "stealthEff": 1.0,
        "interceptMod": 1.0
    },
    "building":
    {
        "buildingID": "testBuilding",
        "type": "economic",
        ...
    }
}
```  

use bot for main controls, like when user opens their nation an image of their nation is rendered and attached in the bot message with a 5x5 grid button for interection  
each player can have multiple nations, one for each "room" (originally a room is a server, so one player would only have one nation per server, having a room system changes to each player have up to a nation in each room) a server can hold multiple rooms if rooms system is implemented, or else it's one nation for each server  
