#Source Code File Contents
This is a rundown of the important source code files for PolyBrowser, their function and contents.

**chrome.manifest**  Sets which of PolyBrowser's files overlay or replace of the native Firefox files

**PolyBrowser.xul** Overlays Firefox's browser.xul, which is where much of the browser is defined.  Includes commands, shortcuts, overall layout and menus.

**pBrowserHelper.js** Includes code for many core functions for PolyBrowser, including loading websites, navigating between tabs and other key utility functions.

**pObserverHelper.js** Contains functions that observe tabs that are opened in the background (Layer 1) and opens them in PolyBrowser (Layer 2) instead.