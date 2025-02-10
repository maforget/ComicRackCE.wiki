First I highly suggest you read the Organizer guide. A link is found in the Help section of the Community Edition. You can find it in **Help => Help => Download The Organizer Guide (Gdrive)**. This will explain a LOT of things.

#### Why do that?

By default ComicRack will save your data inside its database. By doing the following, a file named `ComicInfo.xml` will be created inside each archive with its metadata. So if you move your file or your database craps out _most_ of the metadata will be safe with the actual comic file.

* First enable the following option **Preferences => Advanced => Allow writing of Book info into file**.
* Then your files **NEED** to be a CBZ (Not just renamed, but an actual ZIP file).<br/>
  You can convert them via **Right-Click => Export Books => Convert to CBZ**.
* When there is data to update, an Orange star will appear on the cover of the comic. **Right-Click => Update Book Files**.

---
#### Why not do that?

The program also saves the metadata inside an alternate NTFS stream for safe keeping. You can check if it exists by typing `dir /R` in a command prompt (`gi * -Stream *` in powershell). You should see 2 entries of your file, one ending with `<filename>:ComicRackInfo:$DATA`. This is your alternative stream. You can read it by typing `notepad <filename>:ComicRackInfo`. It will open the ComicInfo inside notepad.

This is important to know if you are using a NAS like Unraid. Because most Linux file systems used by NAS-es don't understand NTFS alternative streams it will corrupt your files. In that case, you can either disable the writing book info or activate a compatibility setting like _**Enable macOS interoperability**_.

The NTFS Stream is not created by simply exporting a file, but when it is updated automatically or manually. You can now disable reading/writing it with a `DisableNTFS` option in ComicRack.ini (or `-ntfs` command line switch). Useful for NAS systems that don’t support it.