**Prerequisite**:
You must have nodejs installed on your machine available here: [https://nodejs.org/en/](https://nodejs.org/en/)

Then open a command prompt and go to the directory where the stick game files are located and run the command "**npm install**"

Then to start the game: "**node index.js**"

For play at your servers change **var socket = io.connect('http://stick-game.thomas-t.fr:80');** to **var socket = io.connect('http://127.0.0.1:3032');**

The game will be available at the following url: "**127.0.0.1:3032**"