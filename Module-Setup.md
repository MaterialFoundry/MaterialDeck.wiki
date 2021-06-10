You can enter the module setup in Foundry by pressing 'Game Settings' (cogs icon) in the sidebar on the right, and then pressing 'Configure Settings'. This will open the 'Configure Game Settings' screen, where you have to press the 'Module Settings' at the top. Then go to the Material Deck section.<br>
<br>
At the top you will find 3 buttons:
* Playlist Configuration
* Macro Configuration
* Soundboard Configuration

These will be explained in the relevant wiki pages for the specific actions: [Playlist Actions](https://github.com/CDeenen/MaterialDeck/wiki/Playlist-Actions), [Macro Actions](https://github.com/CDeenen/MaterialDeck/wiki/Macro-Actions) and [Soundboard Actions](https://github.com/CDeenen/MaterialDeck/wiki/Soundboard-Actions).<br>
<br>
Below that, you will find the following settings:
* **Enable module**: Ticking this box enables the module
* **Stream Deck Model**: Select the model of your stream deck. This is optional, all it does is change the amount of macros and sounds that you can assign in the macro and soundboard configuration screens. If you have a smaller Stream Deck, you might not want to have a screen filled with 64 macros, since you probably won't use that many (you can, if you want to, though)
* **Material Server Address**: Fill in the address of Material Server. See below.

### Material Server Address
Finding the correct Material Server address can be a bit confusing. The important thing is that you distinguish between the Foundry server and your Foundry client. When you use Foundry, there is a single server, and multiple clients (one for each player). The client is usually a web browser, but this can also be the Foundry app if you use that to access the game.<br>
For setting the address, the location of the Foundry server does not matter. It can be on your pc, on the Forge, or anywhere you want.<br>
For most people, the Foundry client (either a browser or the Foundry application), the Stream Deck and Material Server are on the same computer. In this case, you can (usually) set the address to 'localhost:3001'.<br>
Only if you have the Stream Deck and Material Server on a different computer, do you need to change the address to something else. In this case, when you start Material Server, it will print the IP, simply input that as the Material Server Address. I do not recommend this setup, but it can work if you really want it.<br>
**Even if you think you need to set the address to anything different than 'localhost:3001', I suggest you first give 'localhost:3001' a try.**<br>
<br>
If the address is 'localhost:3001', the Foundry server can be either secure or insecure.<br>
If the address is different (because Material Server and the Stream Deck are on a different computer), you will have issues if the Foundry server is secure.<br>
<br>
If, for some reason, you still have issues with a secured Foundry server, you could try the following (you will need to have Material Server and the Stream Deck on the same computer as your Foundry client):<br>
*Chrome: Navigate to `chrome://flags/#allow-insecure-localhost`, and enable it<br>
*Firefox: Navitage to `about:config`, search for `network.websocket.allowInsecureFromHTTPS` and set it to `true`<br>
<br>
More info on the server can be found [here](https://github.com/CDeenen/MaterialServer)<br>

![](https://github.com/CDeenen/MaterialDeck/blob/Master/wiki/img/ModuleSettings.png)