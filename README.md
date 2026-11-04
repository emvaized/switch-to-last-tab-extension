# <img src="src/icon.png" height="27px"/> Switch to Last Tab

[![Mozilla Add-on Version](https://img.shields.io/amo/v/switch-to-last-tab?label=version&color=red)](./CHANGELOG.md)
[![Chrome Web Store](https://img.shields.io/chrome-web-store/users/fjlgelphlhelbgaeeaemppffmcepbjno?label=users&logo=googlechrome&logoColor=white&color=blue)](https://chromewebstore.google.com/detail/switch-to-last-tab/fjlgelphlhelbgaeeaemppffmcepbjno)
[![Mozilla Add-on](https://img.shields.io/amo/users/switch-to-last-tab?color=%23FF6611&label=users&logo=Firefox-Browser)](https://addons.mozilla.org/firefox/addon/switch-to-last-tab/)

Fast and lightweight extension which allows to quickly switch to last accessed tab. 

There are many extensions that do the same, but they use complex code, storing their own history of tabs. There's no need to reinvent the wheel, when your browser already does that.
This extension uses minimal code and only native functions to achieve the same result. 

<a href="https://chromewebstore.google.com/detail/switch-to-last-tab/fjlgelphlhelbgaeeaemppffmcepbjno"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get for Chrome"></a> 
<a href="https://addons.mozilla.org/firefox/addon/switch-to-last-tab/"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get for Firefox"></a>

**Features**
- No complicated code for tab tracking, just pure and straightforward sorting on each call
- Works right after browser restart
- Adds a toolbar button which switches to last tab on click
- Provides a keyboard hotkey (default: Alt+Q, change on `chrome://extensions/shortcuts` page)
- Slightly changes icon on each click to easier distinguish between tabs
- Option to show a small badge when switched to previous tab, which will be removed once you switch to another tab
- Option to focus last active tab when current tab closed 

This extension is based on [Last Tab Button](https://github.com/pruna00/lasttabbtn), which I adapted for Chrome, updated icon, optimized code and added few features which I missed.