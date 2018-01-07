## General
Commands for this plugin are always beginning with `/worlds` (you can also use `/ws` which is shorter).

## List
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds list` | `worlds.list` | `/worlds list` | `/ws ls` | Show the names of all worlds on the server

## Create
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds create <worldname>` | `worlds.admin.create` | `/worlds create mycoolworld` | `/ws cr mycoolworld` | Create a world with the name `mycoolworld`
| `/worlds create <worldname> <type>` | `worlds.admin.create` | `/worlds create mycoolworld NETHER` | `/ws cr mycoolworld NETHER` | Create a world with the name `mycoolworld` and the type `NETHER` (can be `NORMAL`, `FLAT` or `NETHER`).

## Removing, (un)loading and teleporting
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds remove <worldname>` | `worlds.admin.remove` | `/worlds remove mycoolworld` | `/ws rm mycoolworld` | Remove the world with the name `mycoolworld`
| `/worlds load <worldname>` | `worlds.admin.load` | `/worlds load mycoolworld` | `/ws ld mycoolworld` | Load the world with the name `mycoolworld`
| `/worlds unload <worldname>` | `worlds.admin.unload` | `/worlds unload mycoolworld` | `/ws uld mycoolworld` | Unload the world with the name `mycoolworld`
| `/worlds teleport <worldname>` | `worlds.admin.teleport` | `/worlds teleport mycoolworld` | `/ws tp mycoolworld` | Teleport into the world with the name `mycoolworld`

## Copy and rename
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds copy <from> <to>` | `worlds.admin.copy` | `/worlds copy theoldworld anotherworld` | `/ws cp theoldworld anotherworld` | Copy the world `theoldworld` to the world `anotherworld`
| `/worlds rename <from> <to>` | `worlds.admin.rename` | `/worlds rename theoldworld thenewworld` | `/ws rn theoldworld thenewworld` | Rename the world `theoldworld` to the world `thenewworld`

## Set flags
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds set` | `worlds.admin.set` | `/worlds set` | `/ws st` | List all flags in a world
| `/worlds set permission <permissionstring>` | `worlds.admin.set` | `/worlds set permission you.arecool` | `/ws st permission you.arecool` | Only players with the permission `you.arecool` are allowed to join the world
| `/worlds set gamemode <gamemodename>` | `worlds.admin.set` | `/worlds set gamemode creative` | `/ws st gamemode creative` | Set the gamemode of a world to `creative` (possible values are `survival`, `creative`, `adventure` or `spectator`)
| `/worlds set build <value>` | `worlds.admin.set` | `/worlds set build true` | `/ws st build true` | Allow building in this world by setting the value to `true`
| `/worlds set pvp <value>` | `worlds.admin.set` | `/worlds set pvp false` | `/ws st pvp true` | Disable PvP in this world by setting the value to `false`
| `/worlds set damage <value>` | `worlds.admin.set` | `/worlds set damage true` | `/ws st damage true` | Enable damage in this world by setting the value to `true`
| `/worlds set drop <value>` | `worlds.admin.set` | `/worlds set drop false` | `/ws st drop true` | Disable dropping items in this world by setting the value to `false`
| `/worlds set hunger <value>` | `worlds.admin.set` | `/worlds set hunger true` | `/ws st hunger true` | Enable hunger in this world by setting the value to `true`
| `/worlds set fly <value>` | `worlds.admin.set` | `/worlds set fly true` | `/ws st fly true` | Allow flying in this world by setting the value to `true`

## Unset flags
| Command | Permission | Example | Short example | Example description |
| - | - | - | - | - |
| `/worlds unsetset permission` | `worlds.admin.unset` | `/worlds unset permission` | `/ws ust permission` | Remove the permission for this world so everybody can join
| `/worlds unsetset gamemode` | `worlds.admin.unset` | `/worlds unset gamemode` | `/ws ust gamemode` | Remove the gamemode for this world so it's not changed when joining the world
| `/worlds unsetset build` | `worlds.admin.unset` | `/worlds unset build` | `/ws ust build` | Don't allow or forbid building in this world like the plugin wasn't there
| `/worlds unsetset pvp` | `worlds.admin.unset` | `/worlds unset pvp` | `/ws ust pvp` | Don't allow or forbid PvP in this world like the plugin wasn't there
| `/worlds unsetset damage` | `worlds.admin.unset` | `/worlds unset damage` | `/ws ust damage` | Don't allow or forbid damage in this world like the plugin wasn't there
| `/worlds unsetset drop` | `worlds.admin.unset` | `/worlds unset drop` | `/ws ust drop` | Don't allow or forbid dropping items in this world like the plugin wasn't there
| `/worlds unsetset hunger` | `worlds.admin.unset` | `/worlds unset hunger` | `/ws ust hunger` | Don't enable or disable hunger in this world like the plugin wasn't there
| `/worlds unsetset fly` | `worlds.admin.unset` | `/worlds unset fly` | `/ws ust fly` | Don't allow or forbid flying in this world like the plugin wasn't there