## A directory of your project's very own

* To keep things simple for the programmers and you (the dashing young researcher), you should pick a single directory to be your project’s directory.
* It’s a good idea to choose a directory that is automagically backed up and/or that you might want to share with others (a la [Dropbox](https://www.dropbox.com/) or [Google Drive](https://drive.google.com/) – or for the more security-minded - [SpiderOak](https://spideroak.com/).
* This directory will hold subdirectories for contextual information (i.e. data about people, places and things related to the texts), images, and transcriptions. Later, while you’re working on your next major breakthrough in historical linguistics, you could also store other related data and/or search results here.
* Most importantly, create a sub-directory called `contextual_info` (yes, all lowercase with the underscore-thingy in the middle). The Java code looks in this directory for contextual information, allowing you to link the same contextual info to many documents. At some point, you’ll be able to set this in the Oxygen Options, but we ain’t that far along yet…
* You should also create sub-directories called either `images` or `facsimiles`. Within this directory, create a single sub-directory for each text that you will transcribe. Then you can link to these files from the TEI texts using the `<facsimile>` element.
* Also create a directory called `transcriptions`. If you plan to create composite TEI texts (i.e. one big text made of lots of smaller texts of different types), then you might want to create a separate sub-directory for each text. This is something to be added in the future.
* Also, **DO** come up with a naming system for your texts. Your project should develop general guidelines for this – follow them and make sure the IDs are clear to you (i.e. human readable). Use these IDs to name your transcription and image files and sub-directories – this creates an inherent link between these items within the file system itself.

## Oxy-Projects

* Once your project directory is setup, you’ll need to configure Oxygen to work with it.
* Oxygen uses the concept of projects to organize files and folders related to a specific project
* The project is really a file called {your project name}.xpr (the extension is for XML Project).
* In Oxygen, `Choose Project` > `New Project…` and save the file into the directory you just setup. Name it whatever you want to call your project. For example, The city you're working on: `Amsterdam`
* You’ll see a new file created in the root of the directory you chose. This holds all the pointers to other directories as well as settings specific to the project (though that isn’t important right now ;-)
* Projects are managed on the left-hand side of the Oxygen screen. Right-click on the Project name and use Add Folder… several times to add the subdirectories you just created. Oxygen now has links to these files and you can browse them as you would on your file system. (Note: you can also add just the root directory, but I prefer having each separate)

## Contextual Information

* Now you need to initialize your contextual information, so you can start adding to it as you transcribe. 
* Choose `File` > `New…`  In the tree, expand `HisTEI` (or your project's name) underneath the `Framework templates` folder. Select one of the templates for contextual information (i.e. person, place, org, or genre) and click `Create`. 
* This will open the file in Oxygen. Save it into the `contextual_info` directory you created earlier with the exact same name as in the previous list (i.e. `person.xml`, `place.xml`, `org.xml` or `genre.xml`). 
* Do this for each file and save it in your `contextual_info` directory. 
* After these files are in place, as you make changes, the dropdown boxes will be updated within the texts you’re working on.