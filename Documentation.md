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
/fly {player} | proton.fly, proton.fly.other | *None*
/tp [player] {player} | proton.tp, proton.tp.other | *None*
/tphere [player] | proton.tphere | /s [player]
/tpcoords [x] [y] [z] | proton.tpcoords | /tppos [x] [y] [z]
/sethome | proton.sethome | *None*
/home {player} | proton.home, proton.home.other | *None*
/setspawn | proton.setspawn | *None*
/spawn {player} | proton.spawn, proton.spawn.other | *None*
/vanish {player} | proton.vanish, proton.vanish.other | *None*
/top | proton.top | *None*
/speed [number] {player} | proton.speed, proton.speed.other | *None*
/blacklist [argument] {player} | proton.blacklist, proton.blacklist.reset | *None*
/whitelist [argument] {player} | proton.whitelist, proton.whitelist.reset | *None*
/time [set] [argument] | proton.time | *None*

## Neutron

*[] = Required || {} = Optional*

**Note** *`neutron.chat` is the only permission. Please only apply the node to Administrative groups.*

Command | Permission | Alias
--- | --- | ---
/chat create [name] | neutron.chat | *None*
/chat remove [name] | neutron.chat | *None*
/chat prefix [name] | neutron.chat | *None*
/chat suffix [name] | neutron.chat | *None*
/chat addPlayer [name] | neutron.chat | /chat setPlayer [name]

## Electron

*[] = Required || {} = Optional*

**Note** *`neutron.chat` is the only permission. Please only apply the node to Administrative groups.*

Command | Permission | Alias
--- | --- | ---
/balance (player) | electron.balance, electron.balance.other | /money, /bal
/pay [amount] [player] | electron.pay | *None*
/request [amount] [player] | electron.request | *None*
/economy [argument] [amount] [player/*] | electron.economy | /eco