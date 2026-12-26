# cookie-jar

A password manager for Windows 11.

## Download

**[Download cookie-jar for Windows](https://github.com/salimhankurul/cookie-jar-releases/releases/latest/download/cookie-jar-setup.exe)**

1. Open the downloaded file.
2. Windows says that it doesn't know the program, because cookie-jar has no paid certificate. Click *More info*, then *Run anyway*.
3. Click *Install*. Windows may ask for admin rights, because cookie-jar goes into Program Files.

You need Windows 11, a TPM chip that is switched on, and an email address. If Windows' *Smart App Control* is switched on, it blocks the setup.

## The extension for Chrome

It fills in your logins and saves new ones. The setup puts it into `C:\Program Files\cookie-jar\chrome`, and there it updates together with cookie-jar.

To load it by hand, there is also **[the extension alone](https://github.com/salimhankurul/cookie-jar-releases/releases/latest/download/cookie-jar-chrome.zip)**. It needs cookie-jar on the same PC and doesn't update itself.

1. Unpack the file into a folder that stays there.
2. Open `chrome://extensions` in Chrome and switch on *Developer mode*.
3. Click *Load unpacked* and choose the folder.
4. In cookie-jar, open the settings and click *Connect* next to *Chrome*.

## Updates

cookie-jar finds new versions by itself. When one is ready, its first page has a link, *Update*, and the page *About* has a button. One click installs it. It takes only versions with the right signature.

## This page

This project has only the finished versions, not the source code of the programs. Every version has three files:

| File | What it is |
|---|---|
| `cookie-jar-setup.exe` | Installs, updates and uninstalls cookie-jar |
| `windows.json` | Version, size, SHA-256 and signature of the setup. Installed copies read it |
| `cookie-jar-chrome.zip` | Only the extension for Chrome |
