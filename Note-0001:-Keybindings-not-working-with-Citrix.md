## Symptom
IDMacs keybindings, such as Ctrl+F2 to perform a syntax check, don't work as expected. Instead of triggering the syntax check, the key combination triggers an MS Windows operation such as opening the start menu.
## Additional Keywords
none
## Reason and Prerequisites
IDMacs is running on a remote Windows machine which you access via Citrix Receiver (formerly known as ICA Client). Citrix Receiver by default uses some shortcut keys that conflict with IDMacs keybindings.
## Solution
The solution suggested here will disable all Citrix shortcut keys globally for your Windows client machine, i.e. for any Citrix published application that you access from there. Please refer to [Citrix Knowledge Base Article 14753](http://support.citrix.com/article/CTX14753), specifically to the INI file reference for Citrix Receiver linked from there, to explore other options.

On the Windows client machine from which you access the remote environment via Citrix, edit the APPSRV.INI initialization file for Citrix Receiver with a text editor. Note that there will typically be several instances of this file on any client machine. The file instance you'll need to edit for these settings to take effect is the APPSRV.INI at the user profile level. On a client machine running Windows 7, the location of this file is

    %APPDATA%\ICAClient\APPSRV.INI

The environment variable %APPDATA% will typically resolve to a path such as
 
    C:\Users\<your_user_name>\AppData\Roaming

In the section [WFClient] of this file, add the lines listed below. If there already are lines in your APPSRV.INI setting any or all of these keys to values other than (none), delete these existing settings first.

    Hotkey1Shift=(None)
    Hotkey1Char=(None)
    Hotkey2Shift=(None)
    Hotkey2Char=(None)
    Hotkey3Shift=(None)
    Hotkey3Char=(None)
    Hotkey4Shift=(None)
    Hotkey4Char=(None)
    Hotkey5Shift=(None)
    Hotkey5Char=(None)
    Hotkey6Shift=(None)
    Hotkey6Char=(None)
    Hotkey7Shift=(None)
    Hotkey7Char=(None)
    Hotkey8Shift=(None)
    Hotkey8Char=(None)
    Hotkey9Shift=(None)
    Hotkey9Char=(None)
    Hotkey10Shift=(None)
    Hotkey10Char=(None)