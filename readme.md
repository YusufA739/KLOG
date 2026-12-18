# Instructions

## Step 1: Create a python virtual environment (or install dependencies globally)

Clone the repo/download it and open up the root folder in vscode etc.

In VScode or any other platform, create a .venv I used pip but you can use uv

If you don't know how to do this there are many tutorials on this.

Once set up, if requirements aren't installed, run this in the integrated terminal:

"py -m pip install -r requirements.txt"

## Step 2: Create a Discord Bot

Go to [this link](https://discord.com/developers/applications), then create a new application by clicking "New Application".

![](images/image1.png)

Next, go to the Bot tab. You should be taken there. If you weren't, go to the homepage (the first link) and then click the bot that you just created (if you have not created a bot before, its just the only one there. If you have, it will be the last one)

![](images/image3.png)

Now, enable all the "Priveleged Gateway Intents" settings. Also, reset your token, then copy it to notepad and keep it safe somewhere - like a password manager etc.
![](images/image2.png)

Now, add the bot to a server. Go to the -installation- OAuth tab, on the side panel.

![](images/image3.png)

Then, copy the URL on that page. Open [Discord](https://discord.com/channels/@me) in a new tab. Make a server. Now, open a new tab and paste the URL you copied from earlier. Add it to the newly created server.

![](images/image4.png)

# Step 3: Modify the Python Script

Go to the script, remove these lines as we are building an exe, so importing the files will be less elegant and harder to bait someone into double clicking and running the file.

Remove lines from this image.

![](images/image5.png)

Now, copy token and paste it into here as a string.

![](images/image6.png)
![](images/image7.png)

Go to the server you made for this process, right click a channel and "copy channel ID".
This is where all they keys from the logs will be sent to.

![](images/image8.png)

Paste the channel ID. This will be an integer.

![](images/image9.png)

Finally, run the commands in "commands.ps1" by using the command: "./commands.ps1" in a Powershell terminal or right click and "run with Powershell". Or, just copy and paste the file contents and run this in a Powershell terminal in the same directory.

![](images/image10.png)

![](images/image11.png)

![](images/image12.png)

You should have an .exe in the project root.

Rename this .exe to make it more conspicuous for the end-user. You can also change the image of the .exe using Nuitka or other alternatives.

#

<b>
NOTE: Artificial Intelligence CAN decompile this (even on free plans) so make sure your bot is not used in any other servers. Sometimes I've reused a bot, and then I'll use that token for other stuff.
</b>

#

Open issues if there are any and I will amend this readme.

#

######

~Yusuf739
