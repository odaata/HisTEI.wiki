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

### So let's get going. 

First you need to install Oxygen XML Editor (version **15.2** or higher). You can get it from [here](http://oxygenxml.com/download_oxygenxml_editor.html). They offer a one month trial period, but you'll have to buy a license, if you want to use it long-term. I know, I know, that's not cool, but it's easier than trying to come up with your own XML editor and the academic prices aren't bad.

### Dude, now what?

Once you have Oxygen installed, here are the steps you need to follow to install the framework of your choice:

*     Click on the `Options` menu and then `Preferences...` 
*     Select `Add-ons` in the left-hand column
*     Ensure `Enable automatic updates checking` is checked
*     Click the `Add` button on the bottom right
*     In the `URL` box, type or copy/paste the URL to the HisTEI framework you're interested in
*     Click `OK`
*     Close out of the `Options` screen
*     Click on the `Help` menu and then `Manage add-ons...`
*     Oxygen will look for new versions of the add-on and then you can select it to be installed
*     Accept the license
*     The package is not yet signed, but will be at some point in the future
*     Restart Oxygen and then you'll see your framework in action next time you load a TEI file
