# Compiling PolyBrowser
As discussed in the Code Overview section of the Wiki Home Page, PolyBrowser is divided two layers.  Layer 1 is a rebranded Firefox clone, and Layer 2 contains all of PolyBrowser's functionality in extensions.  So to work on PolyBrowser, you generally don't need to do any code compiling because extensions don't require any compiling.  However, if you wish to build the Layer 1 source code, follow these steps:

**Step 1** Download and Layer 1 source code here (#<a href="https://polybrowser.com"><img src="http://polybrowser.com/wp-content/uploads/2014/02/Lens-Logo-106.png" align="right" hspace="10" vspace="6"></a>PolyBrowser

**The Panoramic Web Browser**</br>
Let's re-imagine web browsing, together.
</br></br>
[**Learn More and Download It at PolyBrowser.com**](https://polybrowser.com)</br>

##A New Way to Browse

<img src="https://polybrowser.com/wp-content/uploads/2014/10/Slide-final4.gif" align="right" hspace="15" vspace="6">
* **Panoramic Navigation** Stitches websites together
* **Zoom In and Out** To see all of your websites at once
* **Save Tabs to the Cloud** Capture and share your tabs as a [PolyMark](http://polymarks.com)

</br></br>

##Source Code
To understand the source code and build PolyBrowser, visit the [PolyBrowser Wiki](https://github.com/PolySuite/PolyBrowser/wiki)
</br>

##Contributing
All contributions are welcome. Send us a Pull Request.    Submit bugs and feature requests to the Issue Tracker in this repo. For more information, email info (at) polysuite.com.

##License
* PolyBrowser is provided under the Mozilla Public License (MPL2.0) (https://www.mozilla.org/MPL/2.0/)
* The name "PolyBrowser" as well as logos and images provided are trademarks of [PolySuite, LLC](http://polysuite.com), all rights reserved
) (1.5GB) Note: This is the source code for Firefox Release Version 36, which is the last confirmed compatible version.  Later versions may or may not require additional code changes.

**Step 2** Follow instructions provided by Mozilla for "Build Prerequisites" for setting up your environment to build Firefox (https://developer.mozilla.org/en-US/docs/Simple_Firefox_build)  

* Skip the instructions for downloading the source code... You already have it.

**Step 3** Modify the file in the PolyBrowser root called "mozconfig". This file provides build instructions to the compiler.

* If you're not familiar with how mozconfig works, remove all lines except for the one that says "ac_add_options --enable-official-branding" (PolyBrowser's branding is in the "Official" folder)
* To understand how mozconfig works, read this Mozilla reference (https://developer.mozilla.org/en-US/docs/Configuring_Build_Options)

4) Follow the Mozilla instructions to build

#Assembling PolyBrowser
Once you've compiled the source code and build the Layer 1 browser, the following steps let you assemble the full PolyBrowser experience:

**Step 1** Add a folder/subfolder within the browser directory called /distribution/bundles/ (Goes in /resources/ on OSX) In /bundles/:

* Create a folder called /{a0108b30-8567-11e1-b0c4-0800200c9a66}/ which will contain PolyBrowser's main code from [this repo](https://github.com/PolySuite/PolyBrowser/)
* Create a folder called /superstart/ which will contains the code for PolyBrowser's New Tab page from [this repo](https://github.com/PolySuite/PolyBrowser-newtab)

**Step 2** Download the files contained in the branch called "support-files"

* Create a folder within the /browser/ folder in the root called /defaults/ (if it doesn't already exist)
* Add the /preferences/ and /profile/ folders into /defaults/

**Step 3** Within the /browser/searchplugins/ folder of the browser, add polyfetch-web-search.xml from the downloaded /Search Plugins/ folder
