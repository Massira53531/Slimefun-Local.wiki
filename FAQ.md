## Can I install Slimefun on a Singleplayer world?
No.<br>
Slimefun is a Bukkit / Spigot plugin, so it requires you to have a Bukkit-based Minecraft Server running. Creating such a Server is very easy though, you will be able to find lots of tutorials online. If you want to enjoy Slimefun all on your own, set up a new Minecraft Server on your computer, install the plugin and connect to it using the address `localhost`. Without any extra efforts your server won't be visible to others outside of your local network anyway.

## I have an error/bug with Slimefun
Ok, first things first, join our [Support Server](https://discord.gg/fsD4Bkh) if you aren't in it already and go to `#bug-discussions`. We need to determine if it is a bug, user error or intended behaviour. Note that we **do not accept bug reports on discord, only on GitHub**. But experience has shown that 9 of 10 "bugs" tend to be the result of really outdated plugin versions or similar, so please try to discuss these issues with others on our discord server first, so that developers can focus on confirmed bug reports.

Now, send us the following information (in the `#bug-discussions` channel):
1. Run /sf versions and send us a screenshot. We need the exact versions you are using, otherwise, we will not be able to help you.
"latest" is not helping us at all. So please run that command. (If you don't have access to this command then Shift-Right-Click your Slimefun Guide, you can find your versions in the uppermost middle slot.)

2. Check your console, are there any errors? (If so, then post them via https://pastebin.com/)

3. What do you intend to happen and what is happening?

Please also refer to [this page](https://github.com/Massira53531/Slimefun-Local/wiki/How-to-report-bugs) for a much more in-depth guide on how to report issues.

Once you've sent us all this info then one of our staff or a community member will help you. **Do not ping any role or members**. If some time has passed (15+ mins) then you may ping the helpful role (`@Helpful`). Being impatient and pinging roles/members (**especially staff**) may get you warned or kicked.

## What can I do with stone chunks?
4 Stone Chunks can be put into the [Compressor](https://github.com/Massira53531/Slimefun-Local/wiki/Compressor) to craft one cobblestone.

## How does XYZ work?
If you'd like to know how an item works please refer to [our wiki](https://github.com/Slimefun/Slimefun4/wiki).
> **Note**: The Wiki is still missing pages and is community ran! If you can help add content then please refer to [this guide](https://github.com/Massira53531/Slimefun-Local/wiki/Expanding-the-Wiki)

## How do I repair Slimefun items?
You will need to use the [Auto-Anvil](https://github.com/Massira53531/Slimefun-Local/wiki/Auto-Anvil) and [Duct Tape](https://github.com/Massira53531/Slimefun-Local/wiki/Miscellaneous-Items).

## Can I enchant Slimefun items?
You can only enchant an Item from Slimefun by using an [Auto-Enchanter](https://github.com/Massira53531/Slimefun-Local/wiki/Auto-Enchanter).

## Is it Slimefun or SlimeFun
It's Slimefun, one day everyone will know the correct spelling... one day... maybe... who knows honestly.

## How do energy connectors / cargo connectors work?

Energy regulator range is 7 blocks, **in a straight line** in all directions (north south east west up and down). This means the energy network would look like the attached image, where:
🌟 is the regulator
✅ is a place where energy components are in range
🟥 is a place where energy components are out of range

<img width="443" height="385" alt="image" src="https://github.com/user-attachments/assets/a5e59739-1c22-43f3-b32f-f323fc67d95f" />


If you place an energy connector in any ✅ place, it behaves the same way as a new regulator, extending by another 7 in all directions.

Cargo works just the same, but the range is 6 instead of 7