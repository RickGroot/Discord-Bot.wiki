# Muting people
This command will mute people in your voice channel, this means they won't be able to speak. The mute command will give all muted players a server mute. This also means that they won't be alble to unmute themselves, unless they have those server permissions or bot permissions. This command is great for games like Among Us or other games where you are not allowed to talk.

## Mute everyone
To mute people in your discord server you can use **//mute** or **//m**. These commands will mute everyone that is in your current voice channel. If you're not in a voice channel you cannot mute everyone with this command.

## Mute someone specific
To mute someone specifically you can simply add a name behind the command, for example you can do **//mute @john** or **//m @john**. These commands will only mute the person specified in the command.

## Unmuting
Unmuting is very simple. All you have to type is **//unmute** or **//um**. This will unmute everyone that's in your curent voice channel. If you want to unmute someone specific, you can use **//unmute @john** or **//um @john**.

# Deafening people
Deafening is made with the same concept as muting, but with one difference. With muting you can't speak, and with deafening you cannot hear other people. The deafening command will also give everyone affected a server deafen. They won't be able to undeafen themselves unless they have those server permissions or bot permissions.

## Deafen commands
Deafening works the same as muting. You can deafen everyone in your voice channel with **//deafen** or **//d** and undeafen them with **//undeafen** or **//ud**. To do this to someone specific you can tag them in the command, **//d @john** or **//undeafen @john**.

# How it works
```js
        let voiceChannel = message.member.voice.channel; //gets voice channel of user that sent command

        if (args.length < 1) {      //calls appropriate function
            noArgs();
        } else if (args) {
            withArgs();
        }
```
First the code defines your current voice channel, and detects any arguments that are being passed. Based on the arguments the bot will call the correct function.
```js
        function noArgs() {                 //function for when there are no arguments
            if (!message.member.roles.cache.some(r => r.name === 'Moderator')) { //checks roles
                message.channel.send('You do not have the permissions to do that');

            } else if (!voiceChannel) {
                message.channel.send('You must be in a voice channel!'); //if user is not in a voice channel

            } else {
                message.channel.send(':microphone2::no_entry_sign: Everyone is muted! Don\'t leave if you want your voice back :smiling_imp:'); //if user 
                is in a voice channel

                for (let member of voiceChannel.members) { //for every voice channel member
                    member[1].voice.setMute(true);
                }
            }
        }
```
This function will be called if the command had no arguments. First the function checks your role. Only moderators can use this function because it's quite powerfull to be able to mute everyone in a server. If the role is correct the function will check if you are in a voice channel. If you are not this will be send in the text channel. If everything is correct the bot will mute everyone in the voice channel.
```js
        function withArgs() {               //function for when there are arguments
            if (!message.member.roles.cache.some(r => r.name === 'Moderator')) {    //checks role
                message.channel.send('You do not have the permissions to do that'); //sends message if role is incorrect

            } else if (args && message.mentions.users.size) {

                if (message.mentions.members.first().voice.serverMute === true) { //checks if mentioned user is already muted
                    message.channel.send(args + ' is already muted');     //sends message if user is already muted

                } else {
                    message.mentions.members.first().voice.setMute(true); //sets mentioned member muted

                    message.channel.send('Muted ' + args + ' :microphone2::no_entry_sign:'); //muted player message
                }
            }
        }
```
This function will be called when there are arguments. This function is mostly the same as the previous function, but it mutes only one person. It first checks the role, and then checks if the mentioned user isn't already muted. if that is all true the person will be muted.
The deafening command is coded the same way as the mute command.