# Commands, Permissions, & more

**Quick Links**

> *[Proton](https://github.com/Vehicola/ion-project/wiki/Documentation#proton)*

> *[Neutron](https://github.com/Vehicola/ion-project/wiki/Documentation#neutron)*

> *[Electron](https://github.com/Vehicola/ion-project/wiki/Documentation#electron)*

## Proton

*[] = Required || {} = Optional*

**Note** *`proton.~.other` allows the sender to modify other player's status related to that command.*

Command | Permission | Alias
--- | --- | ---
/gm [number] {player} | proton.gm, proton.gm.other | /gmc, /gms, /gma, /gmsp
/fly {player} | proton.fly, proton.fly.other | ~
/tp [player] {player} | proton.tp, proton.tp.other | ~
/tphere [player] | proton.tphere | /s
/tpcoords [x] [y] [z] | proton.tpcoords | /tppos
/sethome | proton.sethome | ~
/home {player} | proton.home, proton.home.other | ~
/setspawn | proton.setspawn | ~
/spawn {player} | proton.spawn, proton.spawn.other | ~
/vanish {player} | proton.vanish, proton.vanish.other | ~
/top | proton.top | ~
/speed [number] {player} | proton.speed, proton.speed.other | ~
/blacklist [argument] {player} | proton.blacklist, proton.blacklist.reset | ~
/whitelist [argument] {player} | proton.whitelist, proton.whitelist.reset | ~
/time [argument] | proton.time | /day, /night
/weather [argument] | proton.weather | /sun, /rain, /thunder
/head [player] | proton.head | /skull, /playerhead
/clear {player} | proton.clear, proton.clear.other | /ci, /clearinventory
/heal {player} | proton.heal, proton.heal.other | ~
/feed {player} | proton.feed, proton.feed.other | ~
/maxhealth [integer] | proton.maxhealth | ~
/rename [text] | proton.rename | ~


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