This tutorial will show you how to run and test this software.

# Download Git
If you don't have Git on your computer, you can download it here: https://git-scm.com/

# Clone repository
Go to https://github.com/DanZC/phaser-tcg and click on Clone or Download. Click the copy button.

Navigate to a folder on your computer. Hold shift and Right Click -> Open console window here.

In the console type:
 
`git clone `

Paste the URL you copied from https://github.com/DanZC/phaser-tcg (Should end in `.git`)

This is what you should have in the console:

`git clone https://github.com/DanZC/phaser-tcg.git`

Press enter and wait.

# Downloading and Installing Node.js

Go to https://nodejs.org/en/

Click on the button that says v(x.xx.x) LTS (Recommended for most users). (The other one is of people who want the latest and greatest features).

Install it.

# Setting up the server

Navigate to the main folder. (it should be the one with server.js)

Hold shift and Right Click -> Open console window here.

In the console type:
 
`npm install`

It should install all of the dependencies. If not, type:

`npm install express`

# Running the server

Navigate to the main folder. (it should be the one with server.js)

In the console type:
 
`node server.js`

Open a web browser and navigate to localhost:8081

You should see the app!

# Updating to the latest commit

Navigate to the main folder. (it should be the one with server.js)

In the console type:

`git pull`

This should update it to the latest commit.