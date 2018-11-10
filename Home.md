Welcome to the pyKoL_3.x wiki!

Initial work is underway.

Currently working on pulling data from the KoL Mafia data directory. The initial work done by https://github.com/scelis/pykol only pulled the item data and required the Items.py file to be in existence.

I'm using the kol/mafia directory to just pull the data and save it. So this becomes an update mechanism. 

The saved files have a timestamp in the comments.

The overview is to read in the saved file. If the timestamp is more than 7 days pull an update from the mafia source. Or invoked as needed too, such as when a new installation happens. [To do... pull the non-mafia files from git-hub after the initial check-in.]

The "database" isn't a database, it's an in-memory data store. Should we use a local DB? I'm against it. This is pretty simple data and why waste system memory on an abstraction layer that isn't needed.

Note that equipment doesn't have the id numbers that items do. I'm planning to save and map these if I can't convince the Mafia coders to add it.