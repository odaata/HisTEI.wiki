# Welcome to the HisTEI wiki!

HisTEI is an open-source framework for the Oxygen XML Editor that allows historians and historical linguists to transcribe texts in TEI in a word-processor-like view. This wiki serves as the main documentation portal for the project and can be edited by anyone with GitHub access.

## What it is, bro?
The source code is comprised of Java modules, CSS, XML schemas and special settings that Oxygen uses to put them all together in framework files. These files are then packaged for users to install within Oxygen. HisTEI offers a base set of framework files, which projects can then customize for their own use. Currently, there are a few custom frameworks available:

* HisTEI: base framework for English - <http://histei.histei.info/HisTEI.xml>
* EMST: framework for English used by the Emerging Standards project - <http://emst.histei.info/emst.xml>
* Amsterdam: framework for Dutch used as part of my dissertation project - <http://amsterdam.histei.info/amsterdam.xml>
* MIB: framework for the Medieval Irish Bilingualism project - <http://mib.histei.info/mib.xml>

These can all be installed with their corresponding links in Oxygen.

## OK, how do I install this beast?

To automatically install them through Oxygen, enter the URL for the framework you'd like to use in the editor options. When new versions are released, Oxygen can (and will) automatically inform you of updates and allow you to install them.


*     Click on the Options menu and then Preferences... 
*     Select Add-ons in the left-hand column
*     Ensure Enable automatic updates checking is checked
*     Click the Add button on the bottom right
*     With the URL box, type or browse the path to your local Dropbox folder
*     Locate the HisTEI folder and then the folder of the framework you're interested in
*     Select the XML file (e.g. HisTEI.xml) for your framework and click OK
*     Close out of the Options screen
*     Click on the Help menu and then Manage add-ons...
*     Oxygen will look for new versions of the add-on and then you can select it to be installed
*     Accept the license and it's OK that the package isn't signed since you're getting it via Dropbox
*     Restart Oxygen and then you'll see your framework in action next time you load a TEI file
