The software is provided in a standard macOS package, which you'll find at the bottom of the Release page.

## Preparation ##

You **must** have either _Xcode_ or the Command Line Tools installed (the CLTs are a lot smaller). If you have version 15.0 installed, you need to update to at least version 15.1.

_Xcode_ can be downloaded from the App Store.
Install the Command Line Tools by `sudo xcode-select --install`.

If you suspect your copy of the Command Line Tools is old, you can delete it by
```
sudo rm -rf /Library/Developer/CommandLineTools
```
and re-install.

You can find the version of the last installed CLTs by
```
softwareupdate --history | grep Command
```

## Installing ##

Download the binary `.pkg`. It's not signed, so **don't** double-click on it; instead, right-click on it and _Open_. Accept the warning. You will be guided through the installation.

