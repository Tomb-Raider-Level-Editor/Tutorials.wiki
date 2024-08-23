**Original tutorial by Adngel on TEN Discord Server**

# Pushing TEN Boundaries: A Pushable Saga

Greetings, builders! Today, let's dive into the core of pushable objects.

![00](https://github.com/user-attachments/assets/7c3bb5d1-ad94-43b6-a3ba-ffd380a2533a)

## What are Pushable Objects?

These game elements open doors to player interaction—push, pull, and even climb. They're keys to puzzle-solving, adding depth to your levels.

In a level designer's arsenal, pushable objects shine. Craft puzzles, set obstacles, reveal secrets, or create challenging platforms. The possibilities are as vast as your imagination.

![01](https://github.com/user-attachments/assets/a2941332-a6d1-4de7-a538-d92c69970ba8)

Stay tuned as we explore TEN engine implementation, new features, and practical tips in upcoming posts. Elevate your level design game with pushable objects!

## Installation - Bringing Pushables to Life

Ready to breathe life into your levels with pushable objects? Here's a simple guide:

1. Use WadTool to create a new wad. Add a pushable object from another wad you've got (for example, we've got this one in the resource: https://github.com/TombEngine/Resources/raw/main/Wad2%20Objects/Interactables/TEN_Pushable_Object_Climbable.wad2). Save and close WadTool.

![02](https://github.com/user-attachments/assets/7d20e5ad-c950-46c5-be40-3eaa0d1f139c)

2. Open Tomb Editor. Navigate to Level Settings, then Object Files. Click 'Add,' select the wad with your pushable object. Press Apply and Ok.

![03](https://github.com/user-attachments/assets/c3d339ae-84d2-42b6-8b71-73762132727b)

3. Your pushable object is now in the level! Find 'Pushable_Object' and 'Pushable_Object_Climbable' in the Items window. Drag them onto the level floor and compile your level.

![05](https://github.com/user-attachments/assets/a76067e8-ed9c-4b1b-b392-9ea3f497f15c)

4. Jump in-game, and witness your pushable creations in action!

![06](https://github.com/user-attachments/assets/ea34f11b-899d-4022-9e04-ad6d763cf9a9)

## Climbables vs Objects - Rediscovering the Pushable Duo

Embark on the intriguing history of pushables:

### Pushable Objects:
Dynamic and versatile, rooted in Tomb Raider's legacy. Players can push, pull, trigger, and craft puzzles seamlessly.

![08](https://github.com/user-attachments/assets/1a4151cf-a66c-441d-886a-b0cf8675e9c3)

### Climbable Pushables:

A nostalgic revival! Originally climbable in Tomb Raider 1-3, they lost their ascent in Tomb Raider 4. Now, with a simplified setup, they're back to their climbing glory.

![07](https://github.com/user-attachments/assets/7020f36e-ff2b-488b-a9d9-f78f015a8111)

The magic? Their height effortlessly configured in WadTool's collision box. No more complex formulas—just intuitive design!

![09](https://github.com/user-attachments/assets/96623c83-3987-4169-aedb-b5aa11eb92ca)

In WadTool you can resize the collision box pressing the button calculate, or setting the values manually in the Rezize area, for higher control 

##Unveiling OCB Magic

Dive into the enchanting realm of OCBs, unlocking special behaviors for pushable objects and climbable pushables: 

**OCB + 1: Allows to push pushable through edges**

Pushables defy physics! Enjoy new animations made by Gecko as they smoothly glide through edges.

![10](https://github.com/user-attachments/assets/6cfe1608-85cf-4074-8b4a-625dc5114add)
![11](https://github.com/user-attachments/assets/b4924c02-3457-4487-9815-92075da16129)

**OCB + 2: Do NOT align at center**
Embrace control! By adding +2 to the OCB, players can grab pushables without automatic centering.

![14](https://github.com/user-attachments/assets/322e5e8b-3694-4f98-a9e9-0eb834b954a0)
![15](https://github.com/user-attachments/assets/692bd619-f2b3-4bbe-95a8-493844042688)

**OCB + 4: Is Buoyant**
Float or sink! In water rooms, OCB +4 turns pushables into buoyant wonders, gracefully floating to the surface.

![12](https://github.com/user-attachments/assets/51408301-1b54-4871-8ac0-4cbbaae6b419)
![13](https://github.com/user-attachments/assets/c6c18115-c603-455d-8df4-749cdb5b1e24)

**OCB + 8: Classic Block Animations**
Revisit tradition! OCB +8 invokes the classic TR1-TR3 block push animation, a nostalgic touch for Lara enthusiasts.

![16](https://github.com/user-attachments/assets/0dcc6f50-05dd-4b0e-8421-8bd4542637d7)
![17](https://github.com/user-attachments/assets/a59d4b6d-d540-4ea8-93c0-4ca676ec6471)

Lets considerate an Example:
Are you dreaming of a pushable that Lara can push into a lake, and it gracefully floats in water Then combine OCB +1 and OCB +4:

**OCB = 1 + 4 = 5**

Set the OCB to 5 for a magical water-faring experience!

In this table, you can also see a sumary of the OCB values:

![18](https://github.com/user-attachments/assets/444385c3-de93-4d74-9fe8-79644ee05fa6)

