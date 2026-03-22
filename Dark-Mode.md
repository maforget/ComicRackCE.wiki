# Dark Mode

- [How to enable it?](#how-to-enable-it)
    - [ComicRack.ini](#comicrackini)
    - [Editing the Shortcut](#editing-the-shortcut)
- [Plugin support](#plugin-support)
- [Screenshots](#screenshots)

## How to enable it?
There are currently 2 way to enable dark mode. In the future it may be added to the Preferences.

> [!CAUTION]
Only use 1 methods, using both can invalidate the first. 

---

### ComicRack.ini

Edit the `ComicRack.ini` file and locate the following line:

```
; EXPERIMENTAL: Uncomment to run with a dark UI. This is untested, incomplete and will void your non-existent warranty. (Same as -dark)
; UseDarkMode = true
```
 Remove the `;` in front of the `UseDarkMode` and then save the file. 

> [!TIP]
See usages about the `ComicRack.ini` file and how to persist the changes between updates at the top of said file and in the [wiki](https://github.com/maforget/ComicRackCE/wiki/Frequently-Asked-Question#comicrackini)

---

### Editing the Shortcut

Locate the ComicRack Community Edition shortcut and right-click → Properties. At the end of the shortcut add `-dark` and click  Ok/Apply.

<img width="346" height="146" src="https://github.com/user-attachments/assets/a73af0ec-4a08-458a-8097-dff8f46f1472" />
</br></br>

> [!CAUTION]
If you've also modified the `ComicRack.ini` file, using both will invalidate each other. Setting are first set from the `ComicRack.ini` first and upon parsing the command line switches it just inverses the value so turning it back off.

> [!WARNING]
Updating the program will probably replace the shortcut created on your desktop, so if you want a permanent solution you should go with the above option.

#### [Alternative Usage](https://github.com/maforget/ComicRackCE/wiki/Command-Line-Switches#alternative-usage)

<img width="326" height="133" src="https://github.com/user-attachments/assets/126ddc2a-bacd-42d0-9e7d-06e0ce1dbfdd" />
</br>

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


