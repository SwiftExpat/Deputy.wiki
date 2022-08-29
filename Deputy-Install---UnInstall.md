Deputy can be installed to the Delphi RAD Studio IDE using the following instructions

# INSTALL

## Download Expert

Download Here [https://demos.swiftexpat.com/downloads/DeputyExpert.zip](https://demos.swiftexpat.com/downloads/DeputyExpert.zip)

Create a folder named RunTime_ToolKit in %LOCALAPPDATA%\Programs.  The path should look like this:

`C:\Users\--your user name--\AppData\Local\Programs\RunTime_ToolKit`

Extract the Zip contents to: %LOCALAPPDATA%\Programs\RunTime_ToolKit

## Register Expert with IDE

[Registry setting for Deputy Expert ](https://swiftexpat.com/docs/lib/exe/detail.php?id=rttk%3Adeputy%3Ainstall&amp;media=rttk:deputy:registry_key_sample.png)

For each version of the IDE that you have, create a new string named <span style="color:#ff0000;"><strong><em class="u">SwiftExpat Deputy</em></strong></span> and set the value to the DLL for IDE version from the table below:

IDE Version | Reg SubKey | DLL Path (Set your username)
-- | -- | --
11.x | 22.0 | C:\Users\%username%\AppData\Local\Programs\RunTime_ToolKit\SE.IDE.Deputy280.dll
10.4 | 21.0 | C:\Users\%username%\AppData\Local\Programs\RunTime_ToolKit\SE.IDE.Deputy270.dll
10.3 | 20.0 | C:\Users\%username%\AppData\Local\Programs\RunTime_ToolKit\SE.IDE.Deputy260.dll
10.2 | 19.0 | C:\Users\%username%\AppData\Local\Programs\RunTime_ToolKit\SE.IDE.Deputy250.dll


# Uninstall

Remove the Registry keys and delete the DLL's
