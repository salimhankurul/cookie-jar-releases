# cookie-jar

A password manager for Windows 11.

## Download

**[Download cookie-jar for Windows](https://github.com/salimhankurul/cookie-jar-releases/releases/latest/download/cookie-jar-setup.exe)**

1. Open the downloaded file.
2. Windows says that it doesn't know the program, because cookie-jar has no paid certificate. Click *More info*, then *Run anyway*.
3. Click *Install*. Windows may ask for admin rights, because cookie-jar goes into Program Files.

You need Windows 11, a TPM chip that is switched on, and an email address. If Windows' *Smart App Control* is switched on, it blocks the setup.

## Updates

cookie-jar finds new versions by itself. When one is ready, its first page has a link, *Update*. One click installs it. It takes only versions with the right signature.

## This page

This project has only the finished versions, not the source code. Every version has two files:

| File | What it is |
|---|---|
| `cookie-jar-setup.exe` | Installs, updates and uninstalls cookie-jar |
| `windows.json` | Version, size, SHA-256 and signature of the setup. Installed copies read it |
