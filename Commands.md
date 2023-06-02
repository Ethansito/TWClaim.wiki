# Commands

# Tribe Management
Tribes in TWClaim are flexible groups of players used to protect land and assign permissions. Players can be the leader of multiple tribes and can be members of multiple tribes. This allows players to be members of multiple towns as well as organizations independent of towns, such as guilds, that have their own protected property. 

## Create Tribe
/tribe create [name]
You will make a tribe with the name you input unless there is already a tribe with that name. You will be given the leader rank, and the tribe will appear in your tribes list.

## Tribe List
/tribe list
Lists all tribes you own or are a member of.

## Invite Player
/tribe add [player] [tribe]
Invites the player to join your tribe with the member rank. You must have permission to invite players to use this command. The member rank is the default rank for players joining a tribe, and its permissions can be edited with the perms commands.

## Join Tribe
/tribe join [tribe]
A player that has been invited to a tribe uses this command to join the tribe as a member.

## Kick Player
/tribe kick [player] [tribe]
Kick a player from the chosen tribe. You must have permission to kick players to use this command.

## Disband Tribe
/tribe disband [tribe]
Deletes the tribe from the game. Only the leader can disband a tribe.

## Tribe Info
/tribe info [tribe]
Gives information on the tribe. Currently only tells who members are. 

## Create Perms Group
Current perms: 
k - kick
i - invite
r - reinforce/break reinforcements
b - interact with bastions
s - open doors, chests, etc.
p - use perms commands

Perms Code:
The perms code is a string where you specify what perms a perms group gets. If you put kirbsp when creating a group, that group has all perms. Creating a group with rbs means they can reinforce, interact with bastions, and open doors and chests, but they cannot kick, invite, or change perms. 

/tribe perms create [tribe] [group] [perms]
Create a new perms group tribe members can be promoted to and assign its perms. 

## Delete Perms Group
/tribe perms delete [tribe] [group]
Deletes perms group from the tribe and moves all members in that group to the default "member" group.

## Edit Perms Group
/tribe perms edit [tribe] [group] [perms]
Change the permissions a group has. Enter a new perms code that overwrites the current one.

## Promote/Demote Player
/tribe perms promote [tribe] [player] [group]
/tribe perms demote [tribe] [player] [group]
Use promote or demote to switch the perms group a player is assigned to. Promote and demote have no differences and only exist for flavor. 

# Claiming

## Reinforce
Run the below command to enter reinforcement mode:
/tribe reinforce [tribe (optional)] 

If a tribe name is not given, blocks will be reinforced personally, meaning only you will have access to them.

To reinforce blocks, hold a reinforcement material in your hand and right click on the blocks you want to reinforce. Reinforcing a block takes 1 of whatever material you are using.


## Fortify
Run the below command to enter fortify mode:
/tribe fortify [tribe (optional)]

If a tribe is not given, blocks will be fortified personally, meaning only you will have access to them.

To fortify blocks, have reinforcement materials in your inventory, and place blocks. Reinforcement materials will be used to protect your blocks as you place them. 

## Claim
Run the below command to enter claim mode:
/tribe claim [tribe (optional)]

If a tribe is not given, blocks will be claimed personally, meaning only you will have access to them.

To claim blocks, select a region by left clicking the first corner and right clicking the second corner. Then run /tribe claim confirm to confirm your selection.

If you do not have enough of a single reinforcement material to claim the area, but it would be possible to claim the area with multiple reinforcement materials, you will be asked to confirm once again. Click the green confirm text to confirm claiming with multiple materials.

When a claim is confirmed, the blocks in the selected region, including air, will be reinforced with materials from your inventory. 

## Tribe Map
/tribe map

The tribe map allows you to see which blocks are reinforced in an area around the player. Blocks reinforced personally to the player will be represented by green "+" signs, blocks reinforced by a tribe the player belongs to by blue + signs, and any blocks reinforced by other tribes or players with red + signs. White + signs are non-reinforced blocks.

To determine who the owner of a block is, hover over the plus sign to see the name of the tribe or player who reinforced it.

The map is oriented north by default, but this can be adjusted by clicking the desired cardinal direction on the compass. The map is generated from the player's y-level by default, but this can be adjusted by clicking the numbers below the map, which will change the y-level of the map.

## Inspect
/tribe inspect

While in inspect mode, clicking on a block will give you its reinforcement information, meaning its owner, its reinforcement material, and its reinforcement durability.