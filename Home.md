**PixelmonSTS**
Description: Just a Sell to Server plugin for pokemon. If you don't know what STS is, it's just a GUI to sell your pokemon to the server for a certain currency! 
- Custom Currency (check PixelmonSTS/config.cfg) [Default is Coin because that's what sponge's default currency is]
- LP meta nodes for specific cooldowns 
For normal pokemon: (/lp user/group name meta set sts.cooldown number) 
For legendary pokemon: (/lp user/group name meta set sts.cooldown.legendary number) 
For ultrabeast pokemon: (/lp user/group name meta set sts.cooldown.ultrabeast number) 
[If you don't want to give specific cooldowns, the config already has a universal one]
- Custom prices JSON (If you don't want to use the default config prices for a certain pokemon, you can specify the pokemon's name in the names slot (can be more than one, just seperate it with a ,)
(It makes one for you as an example when you first launch with it, it's just a list of legendary pokemon with a 2x multiplier and a UB list with 1.5x multiplier)
- Egg config if you want to make eggs sellable (default is false)
- You can disable boosters (check PixelmonSTS/boosters.cfg)
- Logger to log every trade that happens with a timestamp
Features:
- PC UI (Sell your pokes from the PC directly without needing to get them inside your party each time)
- Bulk Selling (has a max number in the config and only possible from the PC menu)
- Price/Stats button, changes the lore from price to stats and vice versa
- Added Translation

Commands:
/sts (sts.base <- permission node)

Requirements:
- Ecolite
- Pixelmon (of course)
- LuckPerms (not necessary, but you won't have any cooldown specific to user/group)
- Sponge (Use the forge file if you don't want Sponge, this however will mean that you can't use custom currency/LP meta nodes)
- GooeyLibs (Use shadow version if you don't have it on your server, if you do, just use the normal jar)

Please report bugs to me if you decide to use it thank you :D