Welcome to the AdvancedVehicles wiki!
commands:
plane:
description: Summons a plane to your locaition
usage: /plane
moveplane:
description: Not a command a player can run
permission: plane.move.hidden
permission-message: Unknown command. Type "/help" for help
usage: /moveplane
removeplane:
description: Removes the plane
permission: plane.remove
permission-message: §bBruu! I think not
usage: /removeplane
stopmovingplane:
description: Stops the plane from moving
permission: plane.stop
permission-message: §bBruu! I think not

permissions:
plane.move.hidden:
default: true
plane.remove:
default: op
plane.stop:
default: op

Spawn in the plane then run the command to move the plane to get started.
You can add cargo onto the plane.
The plane model is almost finished.
Remove plane does not remove the whole plane, becasue still in development stages.