<a href="contents"></a>

## Contents
- [Working with Chromium based browsers](#working-with-chromium-based-browsers)
- [Working with Google Chrome](#working-with-google-chrome)
- [Working with Brave Browser](#working-with-brave-browser)
  - [Settings / Preferences _Brave Browser_](#settings-preferences)
- [Working with Firefox](#working-with-firefox)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="working-with-chromium-based-browsers"></a>

## Working with Chromium based browsers

Chromium based browsers, ie. **Brave-Browser-Dev.app**, **Google Chrome.app**, and **Chromium.app** have a plethora of settings accessible by going to

```
chrome://settings
```

and

```
chrome://components
```

To get verbose settings, ie. version of browser, command line flags to start the browser, the version of V8, and flash version used by the browser, etc, etc

```
chrome://version
```

To find the **Profile Path** for a Chromium based browser

```
chrome://version
```

search for `Profile Path`

<a href="working-with-google-chrome"></a>

## Working with Google Chrome

A good starting point for customizing Chromium based browsers is to put the below location in the URL bar

```
chrome://about
```

To launch Google Chrome with the ___Developer Tools___ persistentaly open through windows and tabs and on startup.

```fish
open -a "Google Chrome" --args --auto-open-devtools-for-tabs
```

To enable an extension while using _incognito mode_

1. Right click near the three circles on the upper right of the browser and select **Manage Extension** then select the extension you'd like to use in _incognito mode_ by selecting the extension and toggling **Allow in incognito**.

<a href="working-with-brave-browser"></a>

## Working with Brave Browser

### Settings / Preferences
Brave stores its settings on macOS in the below location
```
~/Library/Application\ Support/brave/
```

<a href="working-with-firefox"></a>

## Working with Firefox

To print or list the total number of bookmarks in Firefox

1. Select **Show All Bookmarks** from the **Bookmarks** menu.
2. Click on **All Bookmarks** on the left hand side of the window.
3. In the search input, put a `/` **forward slash** and then Firefox should list all bookmarks.
4. Within the main pane of the Bookmarks window, select all bookmarks, <kbd>⌘</kbd>+<kbd>A</kbd>, and at the bottom of the window, ie. something like **1100 items** should be displayed if all bookmarks have been selected in the Bookmarks window.

<a href="working-with-settings-in-firefox"></a>

### Working with settings in Firefox

The Firefox **Bookmarks Toolbar** can be customized by editing **userChrome.css** in

```shell
$HOME/Library/Application Support/Firefox/Profiles/[HASH.default]/chrome/userChrome.css
```

For my particular use case I remove the bookmark folders icon associated with folders, and use different emojis to represent content stored within the folder to save space on the **Bookmarks Toolbar**.  The settings I use to do this can be found [here](https://github.com/ipatch/dotfiles/blob/master/config/firefox/chrome/userChrome.css)

<a id="useful-links"></a>

## Useful Links

- [**firefox** | allow non standard ports](https://support.mozilla.org/en-US/questions/1083282)

<a id="todos"></a>

## TODOs
