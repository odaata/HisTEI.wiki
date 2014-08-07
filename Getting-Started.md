# Getting Started

1. First, you'll need to install Oxygen and the framework of your choice.
1. Next, you'll need to setup your project directory

EMST Framework for \<oXygen/\> XML Editor

\<oXygen/\>

1.  Think of it as a word processor on steroids – text editing and oh so much more!

2.  EMST framework is a set of schemas, css styles, java modules and special properties in Oxygen, so it’s customized to handle TEI for historical documents

3.  As of now, you need Oxygen version 15.2 installed on your computer

4.  Start by installing/upgrading it, if you don’t have the latest version

5.  I saved some handy files in the EmergingStandards/Oxygen directory in Dropbox including the latest version of Oxygen 15.2 – 32-bit version and 64-bit version.

6.  The frameworks subdirectory contains the files needed to run the framework in Oxygen.

7.  The emst-oxygen.zip file must be unzipped to wherever you installed Oxygen in the frameworks subdirectory (when we get a server we’ll automate this)

{Your Project} Directory

1.  To keep things simple for me (the programmer) and you (the dashing young researcher), you should pick a single directory to be your project’s directory.

2.  It’s a good idea to choose a directory that is automagically backed up and/or that you might want to share with others (a la Dropbox or Google Drive – or for the more security-minded - SpiderOak ;-)

3.  This directory will hold subdirectories for contextual information (i.e. data about people, places and things related to the texts), images, and transcriptions. Later you could also store other related data and/or search results while you’re working on your next major breakthrough in historical linguistics.

4.  Most importantly, create a sub-directory called contextual\_info (yes, all lowercase with the underscore-thingy in the middle). The Java code looks in this directory for contextual information, allowing you to link the same contextual info to many documents. At some point, you’ll be able to set this in the Oxygen Options, but I ain’t that far along yet…

5.  I would also create sub-directories called either images or facsimiles. Underneath this directory, create a single sub-directory for each text that you will transcribe. Then you can link to these files from the TEI texts using the \<facsimile\> element.

6.  I would also create a directory called transcriptions. If you plan to create composite TEI texts (i.e. one big text made of lots of smaller texts of different types), then you might want to create a separate sub-directory for each text. Also, if this is something you need, see me. There isn’t a handy-dandy way to do this in Oxygen yet. In the meantime, just transcribe each individual text in its own file for now.

7.  Also, do come up with a naming system for your texts. The project has general guidelines for this – follow them and make sure the IDs are clear to you (i.e. human readable). Use these IDs to name your transcription and image files and sub-directories – this creates an inherent link between these items within the file system itself.

Projects

1.  Once your project directory is setup, you’ll need to configure Oxygen to work with it.

2.  Oxygen uses the concept of projects to organize files and folders related to a specific project

3.  The project is really a file called {your project name}.xpr (the extension is for XML Project).

4.  In Oxygen, Choose Project \> New Project… and save the file into the directory you just setup. Name it whatever you want to call your project. For my own, I use the city I’m working on: Amsterdam

5.  You’ll see a new file created in the root of the directory you chose. This holds all the pointers to other directories as well as settings specific to the project (though that isn’t important right now ;-)

6.  Projects are managed on the left-hand side of the Oxygen screen. Right-click on the Project name and use Add Folder… several times to add the subdirectories you just created. Oxygen now has links to these files and you can browse them as you would on your file system. (Note: you can also add just the root directory, but I prefer having each separate)

Contextual Info

1.  Now you need to initialize your contextual information, so you can start adding to it as you transcribe.

2.  Choose File \> New…  In the tree, expand EMST underneath the Framework templates folder. Select one of the templates for contextual information (i.e. person, place, org, or genre) and click Create.

3.  This will open the file in Oxygen. Save it into the contextual\_info directory you created earlier with the exact same name as in the previous list (i.e. person.xml, place.xml, org.xml or genre.xml).

4.  Do this for each file and save it in your contextual\_info directory.

5.  After these files are in place, as you make changes, the dropdown boxes will be updated within the texts you’re working on.

Creating your first transcription

1.  Right now, the only template we have defined is for a letter, so I know, let’s create one of those…

2.  Go back to the EMST templates and this time choose the letter. This will load an empty letter into Oxygen.

3.  Get familiar with he various Oxygen tools: left side – outline and project view, top – menus and toolbars, right – attributes, elements

4.  Also important – below the tabs, you’ll see your current location in the XML tree. This in combination with the outline and where the cursor is in the main editor, you’ll know where you are in the document and what’s possible there

5.  If you’re ever unsure, you can always switch to the Text view (button bottom-left side of the main editor). You can see the raw text at the spot where the cursor is.

6.  The outline has custom icons that represent nodes in the tree. In paragraphs, nodes are in=line text and are more difficult to line up with what you’re seeing in the main editor. Despite this, the outline is a great way to figure out where you are in the tree.

7.  The attributes on the right show all possible attributes for the currently selected node in the XML tree. You can edit them directly here (you can also use Alt+Enter to edit them in place in the main editor)

8.  You also have a list of possible elements to add on the right. Use this as well to insert nodes that don’t have toolbar or menu functions (ahem, yet)

9.  Keep in mind that all of these little windows on the sides can be minimized using the little thumb tack icons, so you can maximize the text space. Like, if you for example, are transcribing from an image on the same screen…

EMST Toolbars and Menu

1.  Otherwise, use the EMST toolbars and menu to add and/or modify nodes in the document

2.  These are found at the top of the Oxygen window – the Menu is called, simply, EMST.  From here you can perform all the same actions as with the toolbars.

3.  Oxygen comes with a bunch o’ toolbars that you’ll probably not need. Right-click anywhere on the toolbars and you’ll see a list of possible toolbars. Uncheck or check the ones you find useful. All the toolbars that start with EMST are customized especially for our project (i.e. so make sure they’re all checked).

4.  You’ll probably not need a lot of the default Oxygen toolbars. That’s something to play with on a rainy day here in Holland – so tomorrow in fact ;-) One handy toolbar to keep is the Author Review toolbar – it allows you to add comments and make changes that are tracked as with the MS Word function. This might be useful in your editing process and/or when multiple people are transcribing and reviewing the same document

5.  The XPath toolbar is also handy… If you know XPath of course. It’s not hard to learn and if you want, you can just learn some basic searches to get what you want out of your document. The main thing, it allows you to find things in your documents really quickly, so it’s quite handy. Though, you always have the Ctrl-F function in Oxygen as well for basic string searches.

6.  Once you get it the way you like, it’s not a bad idea to save this layout, so you can always go back to it if you accidentally reset everything.  Go to Window \> Save Layout… and save it wherever you like (though your main directory sounds like a primo spot for it, dude!)

Facsimiles

1.  Click the Choose… button in the \<facsimile\> element (below the TEI Header) or click the button on the Contextual Info toolbar. Select the directory that has all the images related to the current document.

2.  The EMST framework will scan the directory for files and import those files into \<graphic\> and/or \<media\> elements beneath \<facsimile\>.

3.  Currently, the framework only allows JPEG, PNG and PDF files to be attached. If you need more types, let me know which ones and I’ll add them.

4.  During the import, an ID is generated for each File found using an abbreviation for the file type along with a number representing the alphabetical order of the file in the directory. So the first image in the directory when sorted alphabetically gets the ID image\_001 and the first pdf gets the name pdf\_001.

5.  You can change these IDs to reflect something that is easier for you to remember. The ID you come up with must start with a letter and cannot have any spaces or weird characters other than an underscore (\_). So stick close to the pattern. If you put in something that’s not allowed, you should see a red line below it in the editor to show you there’s a problem.

6.  You can link parts of your text to these images and/or pdfs in page breaks and divisions (or main sections) in a text.  Both of these XML nodes (\<pb/\> and \<div\>) have a control labelled Facsimile(s) for linking to images or other media found under the \<facsimile\> node. Each place can have multiple facsimiles associated with it, e.g. several pics of the same, tough to read section of a manuscript). Click more than one box in the control to reflect this.

7.  On a side note, linking just to sections might be useful, for the case when you have a separate pic for the address and/or envelope for each letter you transcribe. You can associate this pic with the just division that holds the address (as opposed to a page break).

EMST Actions

1.  The guts of the EMST framework lie with the actions carried out by the functions and toolbars. I won’t go into detail here – they match up fairly well with what’s in the manual, so you should be able to figure out what they do from there.

2.  You can also experiment with them and see what text the add in thebackground.

3.  There are two basic differences in the data stored in a TEI XML Document: data, like you find in a spreadsheet and text like you’d find in Self Help for Linguists book. When the thing being described is more like spreadsheet data, it’s displayed in blocks – so one line per field – like a form you’d fill out in XML. In other places, text is expected and it’s shown “inline” or so that it flows like text.

4.  When you attempt to insert something new in an area that is spreadsheet-like data, you’ll get a block – these are mainly areas in the TEI Header.

5.  In areas where you’re inserting text, you’ll either wrap the currently selected text or the word in which the cursor is located with a new tag. This will be reflected with a style specifically created for the EMST framework. Otherwise, if it’s a section, a new fragment will be inserted and the cursor will be placed where you should start editing.

6.  Thus, every command you run from the toolbar functions relative to the location of the cursor in the document. If you’re not in a location where the action can be executed, the button will be disabled.

7.  For example, contextual information can be inserted into the TEI Header under the \<creation\> node as block data – meaning there are labels and dropdown boxes to choose a person. Whereas when they are inserted anywhere beneath a \<div\>, they wrap the text and are displayed in yellowish/greenish italic text.

8.  This is a general rule though – the data model we’re using is very complicated and there are times where the button will allow you to insert or wrap something that shouldn’t be allowed at that point. So it is very important that you stay aware of what it’s doing in the background. If it’s in a very wrong place, Oxygen should show you an error and ask you how to handle it.

9.  Mousing over the buttons will allow a tooltip to show. This gives you a longer description of the action to be performed as well as the keyboard shortcut. Learn the shortcuts and save yourself a lot of time and effort!