# Getting Started

### Software requirements
* [Git](https://git-scm.com/downloads) installation
* [Node.js](https://nodejs.org/en/download/) v6 or v7 (you may have to restart your Windows-PC or reopen your terminals to make node and npm accessible)

### Recommended softare for Windows
* [Visual Studio Code](https://code.visualstudio.com/Download) for editing code (don't confuse this with Visual Studio)
* [GitKraken](https://www.gitkraken.com/download) as gui for Git

### First setup of the repository
1. Clone the repository from GitHub. There are at least two ways to do so:
    * You can use the GitHub-Account integration in GitKraken (https://www.gitkraken.com/downloads/gitkraken-for-github-cheat-sheet-v1.6.pdf) without bothering about the protocol to use
    * Or you can use ssh (`git clone git@github.com:Zorbing/polymerexpress.git`) or https (`git clone https://github.com/Zorbing/polymerexpress.git`)
2. Open a terminal in your repository and run `npm install` (as described in the [README](https://github.com/Zorbing/polymerexpress#setup)). This will start the *node package manager* (npm) and tell him to use the `package.json` in the current folder to download and install all required dependencies for this project.
3. Everything is now set up to start coding. The development server can be started as described in the corresponding section in the [README](https://github.com/Zorbing/polymerexpress#start-the-development-server).

### Which languages are used?
* HTML as markup language of the front-end
* CSS as stylesheet language to alter the presentation of the markup
* JavaScript for programming the logic in the front-end (client - executed in the webbrowser) and back-end (server - executed in Node.js)
* TypeScript to write nicer code and compile it to JavaScript
