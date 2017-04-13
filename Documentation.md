# Commands, Permissions, & more

**Quick Links**

> *[Proton](https://github.com/Vehicola/ion-project/wiki/Documentation#proton)*

> *[Neutron](https://github.com/Vehicola/ion-project/wiki/Documentation#neutron)*

> *[Electron](https://github.com/Vehicola/ion-project/wiki/Documentation#electron)*

> *[Photon](https://github.com/Vehicola/ion-project/wiki/Documentation#photon)*

## Proton

*[] = Required || {} = Optional*

**Note** *`proton.~.other` allows the sender to modify other player's status related to that command.*

Command | Permission | Alias
--- | --- | ---
/gamemode [number] {player} | proton.gm/gamemode, proton.gm/gamemode.other | /gmc, /gms, /gma, /gmsp, /gm
/fly {player} | proton.fly, proton.fly.other | ~
/tp [player] {player} | proton.tp, proton.tp.other | ~
/tphere [player] | proton.tphere | /s
/tpcoords [x] [y] [z] | proton.tpcoords | /tppos
/tpall [player] | proton.tpall | ~
/sethome | proton.sethome | ~
/home {player} | proton.home, proton.home.other | ~
/setspawn | proton.setspawn | ~
/spawn {player} | proton.spawn, proton.spawn.other | ~
/effect [player] [effect] [time] {tier} | proton.effect, proton.effect.other | ~
/top | proton.top | ~
/speed [number] {player} | proton.speed, proton.speed.other | ~
/blacklist [argument] {player} | proton.blacklist, proton.blacklist.reset | ~
/whitelist [argument] {player} | proton.whitelist, proton.whitelist.reset | ~
/time [argument] | proton.time | /day, /night
/weather [argument] | proton.weather | /sun, /rain, /thunder
/head [player] | proton.head | /skull, /playerhead
/clear {player} | proton.clear, proton.clear.other | /ci, /clearinventory
/heal {player/*} | proton.heal, proton.heal.other, proton.heal.all | ~
/feed {player/*} | proton.feed, proton.feed.other, proton.feed.all | ~
/maxhealth [integer] | proton.maxhealth | ~
/rename [text] | proton.rename | ~
/back | proton.back | ~
/setwarp [warpName] | proton.setwarp | /warpset
/warp [warpName] {player} | proton.warp, proton.warp.other | ~
/warps | proton.warps | ~
/give [player] [item] {amount} | proton.give | /g
/item [item] {amount} | proton.item | /i
/giveall [item] {amount} | proton.give.all | ~
/iteminfo (item) | proton.iteminfo | /itemdb
/broadcast [text] | proton.broadcast | /alert
/list | proton.list | /staff
/lore [line] [text] | proton.lore | /setlore
/killall [monsters/animals/*] | proton.killall | ~


## Neutron

*[] = Required || {} = Optional*

**Note** *`neutron.chat` is the only permission. Please only apply the node to Administrative groups.*

Command | Permission | Alias
--- | --- | ---
/chat create [name] | neutron.chat | ~
/chat remove [name] | neutron.chat | ~
/chat prefix [name] | neutron.chat | ~
/chat suffix [name] | neutron.chat | ~
/chat addPlayer [name] | neutron.chat | /chat setPlayer

## Electron

*[] = Required || {} = Optional*

**Note** *`electron.~.other` allows the sender to modify other player's status related to that command.*

Command | Permission | Alias
--- | --- | ---
/balance {player} | electron.balance, electron.balance.other | /money, /bal
/pay [amount] [player] | electron.pay | ~
/request [amount] [player] | electron.request | ~
/economy [argument] [amount] [player/*] | electron.economy | /eco

## Photon

*[] = Required || {} = Optional*

Command | Permission | Alias
--- | --- | ---
/photon flags | ~ | ~
/globalSettings [flag] [value] | photon.settings.global | /gs
/worldSettings [flag] [value] | photon.settings.world | /ws

### Flags

Flag | Description | Type
--- | --- | ---
monsterSpawning | Controls the value of Monster Spawning (Hostiles) | world
animalSpawning | Controls the value of Animal Spawning (Passive) | world
tileDrops | Controls drops from players, mobs, & block drops | world
deathMessages | Controls broadcasting Death Messages | global
chatMessages | Controls chat messages | global & world
timeCycle | Controls time-flow | world
