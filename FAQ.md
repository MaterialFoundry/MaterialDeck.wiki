### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

Material Deck is a big and complex module, and requires some setup. If you have any issues, please make sure you've thoroughly read and followed the [installation instructions](https://github.com/CDeenen/MaterialDeck/wiki/Installation) and [module settings instructions](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup).<br>

* [What Stream Deck variants are supported?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#what-stream-deck-variants-are-supported)
* [What game systems are supported?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#what-game-systems-are-supported)
* [My game system is currently not supported, can I still use Material Deck?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#my-game-system-is-currently-not-supported-can-i-still-use-material-deck)
* [Could you add support for [game system]?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#could-you-add-support-for-game-system)
* [Could you add support for [module]?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#could-you-add-support-for-module)
* [Can players use Material Deck?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#can-players-use-material-deck)
* [Does Material Deck work on Windows/OSX/Linus?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#does-material-deck-work-on-windowsosxlinus)
* [Could you add support for StreamPi or Touch Portal?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#could-you-add-support-for-streampi-or-touch-portal)
* [Does Material Deck work with hosting services such as the Forge?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#does-material-deck-work-with-hosting-services-such-as-the-forge)
* [My server is secure (using SSL), will Material Deck work?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#my-server-is-secure-using-ssl-will-material-deck-work)
* [How do I know if my server is secure?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#how-do-i-know-if-my-server-is-secure)
* [I've installed the module, server and Stream Deck plugin, why doesn't it do anything?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#ive-installed-the-module-server-and-stream-deck-plugin-why-doesnt-it-do-anything)
* [I get the error that Material Deck cannot connect to Material Server](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#i-get-the-error-that-material-deck-cannot-connect-to-material-server)
* [Material Server won't run and/or gives an error](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#material-server-wont-run-andor-gives-an-error)
* [Why does the Stream Deck update so slow?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#why-does-the-stream-deck-update-so-slow)
* [Is there any way I can support your work?](https://github.com/CDeenen/MaterialDeck/wiki/FAQ#is-there-any-way-i-can-support-your-work)

# Frequently Asked Questions
## What Stream Deck variants are supported?
All of them, including the mobile version!

## What game systems are supported?
Currently the following systems are supported:
* Dungeons & Dragons 5e
* Dungeons & Dragons 3.5e
* Pathfinder 1e
* Pathfinder 2e
* Shadow of the Demon Lord

## My game system is currently not supported, can I still use Material Deck?
Yes, you can!<br>
Most functions are system agnostic, with the exception of some [Token Actions](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action) and [Combat Tracker Actions](https://github.com/CDeenen/MaterialDeck/wiki/Combat-Tracker-Action), where the system is required to display token stats and to set conditions.<br>
If your system isn't supported, it'll assume DnD5e. You can manually set up the stats using the [custom stats] function, and there's a chance that your systems uses the same conditions as DnD5e.

## Could you add support for [game system]?
Sure! Please [contact me](https://github.com/CDeenen/MaterialDeck#feedback) or open an [issue](https://github.com/CDeenen/MaterialDeck/issues).

## Could you add support for [module]?
That depends on the module and what you want Material Deck to do. Please [contact me](https://github.com/CDeenen/MaterialDeck#feedback) or open an [issue](https://github.com/CDeenen/MaterialDeck/issues).

## Can players use Material Deck?
Yes they can. They'll need to have a Stream Deck connected to their computer, and have Material Server running on that computer. The GM has a user permission configuration where he/she can determine what players can and cannot do.

## Does Material Deck work on Windows/OSX/Linus?
#### Windows
There are no reported issues with Windows 10
#### OSX
Some users have reported issues. [This](https://github.com/CDeenen/MaterialDeck/issues/43) might solve your issue, otherwise, please [contact me](https://github.com/CDeenen/MaterialDeck#feedback) or open an [issue](https://github.com/CDeenen/MaterialDeck/issues).
#### Linux
Elgato hasn't released an official Stream Deck application for Linux, however there is [streamdeck_ui](https://timothycrosley.com/project-7-streamdeck_ui). There is at least one user who has succesfully used that.

## Could you add support for [StreamPi](https://stream-pi.com/) or [Touch Portal](https://www.touch-portal.com/)?
There are currently no plans for either, but this might change in the future.

## Does Material Deck work with hosting services such as the Forge?
Yes it does! Please see below for information on connecting to secured servers.

## My server is secure (using SSL), will Material Deck work?
It will work, but there are a few caveats:<br>
-Material Server will need to run on your local machine (so on the computer you're using Foundry on)<br>
-You must set 'Material Server Address' in the [module settings](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup) to 'localhost:3001'.<br>
<br>
A secure version of Material Server is planned.

## How do I know if my server is secure?
If you're self-hosting, the Foundry server is not secure by default. If it is hosted remotely it is.<br>
To check:<br>
Access Foundry from a browser. For most (or all) browsers: On the left of the address bar you'll either see a closed lock (server is secure), a lock with a red line through it (server is not secure), or the text 'not secure' (server is not secure).<br>
Alternatively, look at the url (invitation link). If it starts with 'http://' it is not secure, if it starts with 'https://' it is secure.

## I've installed the module, server and Stream Deck plugin, why doesn't it do anything?
Is Material Server running?<br>
Is the Stream Deck application running?<br>
Did you either create or install a Stream Deck [plugin](https://github.com/CDeenen/MaterialDeck/wiki/Installation#installing-the-stream-deck-profile-optional)?<br>
Did you enable the module in 'Manage Modules'?<br>
Did you enable the module in the [module settings](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup)?

## I get the error that Material Deck cannot connect to Material Server
Make sure that you've followed the [installation instructions](https://github.com/CDeenen/MaterialDeck/wiki/Installation) closely, including the last section 'Installing Material Server'.<br>
Make sure Material Server is running, and that you've set up the correct Material Server Address in the [module settings](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup). In most cases, the address should be 'localhost:3001', **not the address of your Foundry server!**<br>
The only situation where it should be changed is if you're running Material Server on a different machine than the one you're accessing Foundry from.

## Material Server won't run and/or gives an error
This could be due to various reasons.<br>
Please make sure you've downloaded and installed all the [prerequisites](https://github.com/CDeenen/MaterialServer/blob/master/README.md#prerequisites)<br>
If that didn't solve the issue, you can try running the server from the [source](https://github.com/CDeenen/MaterialServer/blob/master/README.md#running-from-the-source).<br>
Please also [contact me](https://github.com/CDeenen/MaterialDeck#feedback) or open an [issue](https://github.com/CDeenen/MaterialDeck/issues), so I can try to fix the issue in later releases.

## Why does the Stream Deck update so slow?
The update speed depends on how powerful your computer is. Both the module and Stream Deck plugin need to do quite a lot of calculations in order to change the icons. Even on a decently powerful computer it can take a second to update all buttons.<br>
You can try increasing the 'Image Buffer Size' in the module settings. This will allow the Stream Deck plugin to store previously sent images. This will prevent your computer from having to scale and convert the same image every time it has to be displayed. I have noticed a performance improvement of about 25%, but this will depend on the speed of your computer.

## Is there any way I can support your work?
You could consider becoming a patron on the [Material Foundry](https://www.patreon.com/materialfoundry) Patreon page.