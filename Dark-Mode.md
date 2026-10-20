# Dark Mode

- [How to enable it?](#how-to-enable-it)
    - [ComicRack.ini](#comicrackini)
    - [Editing the Shortcut](#editing-the-shortcut)
- [Plugin support](#plugin-support)
- [Screenshots](#screenshots)

## How to enable it?

### Preferences dialog

**Edit → Preferences... → Reader → Display**. A restart is required for settings to be applied.

<img width="784" height="342" src="https://github.com/user-attachments/assets/e04e6b27-53cf-4c24-bfe2-00ad72f0e430" /></br>

> [!Note]
> As of `v0.9.186` the setting as been moved to the Preferences dialog. If you already used dark mode via the ini/command line your setting will be migrated to the new Settings. They should no longer have any affect once the migration has been done. They can still be used but will require that you also enable `OverrideTheme` (command-line "-ot").

---

### INI/Command Line usage

There are 2 way to enable dark mode via INI/Command Line.

> [!WARNING]
> These setting are **OBSOLETE** and should only be used for testing or if you really require a theme to be set via the command line.

> [!CAUTION]
> Only use 1 methods, using both can invalidate the first. 
> 
> Since these settings are migrated to the new Preferences dialog drop-down they will have no effect apart from the 1st load. If you still want to use them you will need to also set `OverrideTheme` (command-line `-ot`).

> [!NOTE]
> `UseDarkMode` (`-dark`) is just a shortcut to set the theme to _**Dark**_, so if you want to force a light theme then you should use `-ot -theme Default` / `-OverrideTheme:true -Theme:Default` (can also be added to the `ComicRack.ini` file).

---

#### ComicRack.ini

Edit the `ComicRack.ini` file and locate the following line:

```
; [OBSOLETE] Setting moved to Preferences. Existing theme are migrated to the new setting on 1st load, so this will not have any effect after that.
; If you still want to use this you will need to also enable OverrideTheme (-ot).
; EXPERIMENTAL: Uncomment to run with a dark UI. This is untested, incomplete and will void your non-existent warranty. (Same as -dark)
; UseDarkMode = true

; Override the theme set via Preferences (same as -ot). Used mainly for testing and debugging. 
; Required to change themes via the ini/command line (UseDarkMode/Theme). 
; OverrideTheme = true;
```
 Remove the `;` in front of the `UseDarkMode` & `OverrideTheme` and then save the file. 

> [!TIP]
See usages about the `ComicRack.ini` file and how to persist the changes between updates at the top of said file and in the [wiki](https://github.com/maforget/ComicRackCE/wiki/Frequently-Asked-Question#comicrackini)

---

#### Editing the Shortcut

Locate the ComicRack Community Edition shortcut and right-click → Properties. At the end of the shortcut add `-ot -dark` and click  Ok/Apply.

<img width="345" height="135" src="https://github.com/user-attachments/assets/677b5518-6a93-4c82-815e-240f21920afa" /></br>

> [!CAUTION]
If you've also modified the `ComicRack.ini` file, using both will invalidate each other. Setting are first set from the `ComicRack.ini` first and upon parsing the command line switches it just inverses the value so turning it back off.

> [!WARNING]
Updating the program will probably replace the shortcut created on your desktop, so if you want a permanent solution you should go with the above option.

#### [Alternative Usage](https://github.com/maforget/ComicRackCE/wiki/Command-Line-Switches#alternative-usage)

<img width="337" height="146" src="https://github.com/user-attachments/assets/2e32cc1d-188c-4cd6-a02f-104124c8d984" />
<img width="339" height="147" src="https://github.com/user-attachments/assets/150efada-08ca-4c59-b832-ea0521505f82" /></br>

> [!NOTE]
Contrary to the above CAUTION, setting the shortcut this way doesn't inverse the value like using the switch.

## Plugin support

Plugins have support for theming. To apply them all you need to do is call `ComicRack.Theme.ApplyTheme(control)` passing either the control to be themed or the form itself in place of the control parameter. You can ensure that theming is supported by checking that the ComicRack version is at least 0.9.182. You can refer to built-in scripts for an example: `Autonumber.py`, `NewComics.py` & `SearchAndReplace.py`.

**Example:**
```python
# Used inside the form itself
def ThemeMe(self):
    if ComicRack.App.ProductVersion >= '0.9.182':
            ComicRack.Theme.ApplyTheme(self)

# Usage
self.ThemeMe()
```
**Alternative:**
```python
def ThemeMe(control):
    if ComicRack.App.ProductVersion >= '0.9.182':
            ComicRack.Theme.ApplyTheme(control)

# Usage
ThemeMe(control)
```

You can also provide dark mode icons and they will be used if available when in dark mode. This only applies to command icons (the ones you can define using `#@Image`). All you need to do is name that alternative icon the same as your regular, but prefixing it with `Dark`. They will be automatically picked up and don't require modifying your scripts. See the Scripts folder for the `Renumber.png`/`DarkRenumber.png` icons as an example.

>[!NOTE]
Theming is done via different way including calls to Windows API, hooking up paint events and applying custom color themes for various types of controls. Normally unmodified plugins should still remain in light mode until modified. But some OS calls for ComicRack itself seems to bleed though to the plugins. For now the only known instance is Library Organizer 2.1.13. That will have a dark button when dark mode is enabled in ComicRack. 

<img width="641" height="494" alt="Known Issue - Library Organizer" src="https://github.com/user-attachments/assets/d24995ea-16a6-4796-a04e-326a77a1307c" />

## Screenshots

<img alt="Thumbnail View" src="https://github.com/user-attachments/assets/fd72a3ff-133c-42ad-beb5-b3259df42a86" />
<img alt="Tiles View" src="https://github.com/user-attachments/assets/0cef4c9a-5f26-45d8-88cb-eaaffc9f5f3c" />
<img alt="Info Panel" src="https://github.com/user-attachments/assets/f4770f80-0dad-4615-8235-b1a51ef55937" />
<img alt="Stacks" src="https://github.com/user-attachments/assets/f5a93ca6-1bc4-4c4c-9c17-561b0ef82dac" />
<img alt="Detail View" src="https://github.com/user-attachments/assets/d819f6ec-e54b-42ca-a3a6-ce926f123019" />
<img alt="Pages" src="https://github.com/user-attachments/assets/157aa801-6d6e-4367-b53c-081426d69819" />
<img alt="Reader" src="https://github.com/user-attachments/assets/877f3b38-858e-4724-90f3-920982c80f40" />
<img alt="Info Dialog" width="902" height="848" src="https://github.com/user-attachments/assets/0a20174c-0928-41ca-87fd-6badf5fca188" />
<img alt="Plugin Support - Amazon" src="https://github.com/user-attachments/assets/1d1f934a-96a7-4665-85bf-ae09b545b2bd" />
<img alt="Plugin Support - Bedetheque" src="https://github.com/user-attachments/assets/2651284a-76e6-4299-900c-de7378273ff1" />
<img alt="Plugin Support - Library Organizer" src="https://github.com/user-attachments/assets/91f54c09-2fc8-47c2-8396-e20db0153242" />


