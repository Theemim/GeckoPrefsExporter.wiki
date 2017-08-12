1. Acquire the latest GeckoPrefsExporter.js.
2. **Look at the contents of GeckoPrefsExporter.js and make sure you are comfortable with what it does**.  This is something that you should *always* do before running something in Scratchpad.  Especially when you will be executing it in browser context.  The default options will produce a non-filtered txt output file with all pref fields included, and stats will go to the console.  Which will be fine for your first run at least.
3. If you like, you can try it in a [test profile](https://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles) or [test portable](https://portableapps.com/apps/internet/firefox_portable) first.
4. It will not use the network unless you choose to save the export file to a networked drive.  So you can use it while offline, if you want to.
4. Open [Scratchpad](https://developer.mozilla.org/en-US/docs/Tools/Scratchpad) and set the environment to browser.
5. Open the [Browser Console](https://developer.mozilla.org/en-US/docs/Tools/Browser_Console) if you want to see the messages that go there.
6. Open the GeckoPrefsExporter.js you reviewed in Step #2 using Scratchpad's Open File feature or carefully copy/paste that file's contents into Scratchpad.
7. Final check: what appears in Scratchpad is OK to execute?
8. Click Run
9. GeckoPrefsExporter.js will read the prefs, prepare its output, then display a file save dialog.  Given the nature of what is stored in prefs, and thus what will be stored in the export file, I recommend that you save the file to a *private* location.
10. Open the saved file with a text editor and behold your preferences.

[Examples](https://github.com/Theemim/GeckoPrefsExporter/wiki/Examples)
