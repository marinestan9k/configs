# Squarefox

Firefox theme which makes the whole browser UI* square.

[*] = Almost, depending on which OS you're using.
On Windows 11, the context menu is still rounded.
You may have to use something like [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher) to make it square.

# Pre-Installation

- Make sure you have Firefox or one of its forks installed. If not, you can download whichever version below\
[Vanilla Firefox](https://www.firefox.com) / [LibreWolf](https://librewolf.net) / [Waterfox](https://www.waterfox.com)

- Most Linux distros will have it already pre-installed. If you're using one of them, you are free to skip this.
Otherwise, replace it with one of the 2 forks listed.

> [!CAUTION]
> Before doing this, you'll have to change some settings so that it can recognize CSS themes
> - For vanilla Firefox, type 'about:config' into the address bar. When it warns you, just click 'Accept the Risk and Continue'
> as we'll be using it once for preparation
> - In the search bar, type 'toolkit.legacyUserProfileCustomizations.stylesheets', then toggle it to 'true'
> - For LibreWolf, there is a toggle in its settings page to enable it, so there is no need for 'about:config' on it

# Installation

1. Type 'about:profiles' into the address bar. This will take you to the Profiles page
2. Click 'Open Folder' on the default profile you're on. This will open the profile folder
3. Create a 'chrome' folder (__not to be confused with Google Chrome__)
4. Download the respective files (userChrome.css, userContent.css)
5. Drag and drop (or if preferred, copy & paste) the files into the profile folder
6. If you've done the preparation steps above, restart the browser. Now you will see your browser entirely square.
