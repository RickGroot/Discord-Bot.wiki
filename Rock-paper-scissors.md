# Rock Paper Scissors
Everyone knows this game, but have you ever played it against a bot? Now is your time to shine and show your prediction skills agains Foxy.

## RPS
RPS stands short for Rock Paper Scissors. To play this game in your server, run **//rps**. This will return a basic message about the game. If you want to play you needto pass an argument.
* **//rps rock**
* **//rps paper**
* **//rps scissors**
After sending one of these commands, the bot will randomly choose a response and checks who wins. Your win or lost is saved in a JSON file, this way you can check your own score, using **//rps score**.

## How it works
This function contains basic functionalities. The bot checks if there are arguments and reacts appropriately to these arguments with a message. If statements are used to check who won the game, like the following example.
```js
            let options = ["rock", "paper", "scissors"]; //gets a random answer
            let answer = options[Math.floor(Math.random() * options.length)];

            if (args == answer) { //all available options for rock paper scissors
                userDraw(answer);
            } else if (args == "rock" && answer == "paper") {
                userLost(answer);
            } else if (args == "rock" && answer == "scissors") {
                userWin(answer);
            } else if {...
```
The if statements call a win, lose or draw function. These functions will for example add a win to the JSON file and send the result to a text channel.
```js
            function userWin(answer) { //gets called when the user wins
            message.channel.send(answer); //channel response message
            setTimeout(() =>message.channel.send("Congrats, you won!"), 800); //channel result message
            addWin(); //calls function that adds a point
        }
```
After this another function gets called. This will add points to the JSON file, which is used to keep track of player scores.
```js
            function addWin() { //adds a win to userdata
            let user = message.author.tag.toString(); //define user

            if (!score[message.author.id]) score[message.author.id] = { //checks if user is in datasheet
                name: user, //add username to object
                rps_win: 0,
                rps_lost: 0
              };
              let userData = score[message.author.id]; //adds a win
              userData.rps_win++;
        }
```
The **//rps score** command can then read the current user score and sends it to the text channel.