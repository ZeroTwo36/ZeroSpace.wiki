# Get started
ZeroSpace is a hosting Platform, that gives you a basic Docker Shell with an image of your Choice.  

In this Wiki, I'll show you how to use ZeroSpace and what you can do with it.


Once you downloaded the CLI, you wanna do `python3 cli.py login --username YourUsername --password YourPassword`. Mind that this is case-sensitive.  

# Create a Server
Creating a Server is simple.  

All you have to do is run `python3 cli.py init`.  
Then you will be prompted to enter a Name for the Container. Please refrain from using spaces, as this will get annoying later on.  
After entering a Name, you'll be asked for an Image. For most cases, `ubuntu:16.04` should be okay, but if you need another Image, make sure it's available on the [DockerHub](https.//hub.docker.com).  
You don't have to change the entry point, this will have no effects.  
After that, the CLI will begin copying some Files over and then will give you a help message.  

You can always re-read that message, it's located in /help.sh.  

# Push and Pull
Since these Docker Shells only provide Ping/Pong-like Usage, Editing a File is hardly possible on the Server-side.  
That's why you can push a file to the Server or pull it down to your Machine.

## Push
To push a file, simply run `python3 cli.py push container-name filepath`.
If you created the Container with a Space in it's name, don't worry, just replace the Spaces with a `-`.

# Pull
Works basically like push, just replace `push` with `pull`.

# Run
Alright, it's time to adress the Elephant in the Room: Communicating with the Server.  

`python3 cli.py run container-name` will connect to the Server and Open a Shell. Note that this is a static ping/pong principle,  
so you only have the shell prompt and that's it. You can't do the python `input` or anything like that without crashing the System,  
because *sadly* Python's Subprocess doesn't permit StdIn. Sad.  
To close the Connection, just type `exit`. That's it.  

# Delete
Time to delete your Container? Alright... `python3 cli.py rm container-name`.  
This will prompt you for confirmation. Removing the Container is an irreversible Action.  

