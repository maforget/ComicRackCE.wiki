## If you plan to ever go back to an older version of ComcRack, before using this feature [BACKUP](https://github.com/maforget/cr-backup-manager/releases/download/v1.1/CR.Backup.Manager_v1.1.crplugin) your `Config.xml` & `ComicDb.xml` (Do a Full Backup with the Backup Manager).

Set it up in the Preferences => Library (at the bottom). There are 10 available Virtual Tags. They can be used as sorting, grouping, stacking and Smart Lists. It uses the same feature that sets the caption in the `ComicRack.ini`. 

To format numbers refer to [this page](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings) on Microsoft's site. In the documentation linked you will see something like `{0:000}`, you basically just need to enter the `000`. The rest is auto inserted, so you could technically pretty much do all the formatting that is linked.

### Known Problem:
- The reason I stated to **backup** before hand, is that if the new columns & smart lists are saved inside your Database & Settings file. If for example you create a smart list containing one of the new Virtual TAG and decide to go back to the OG version, an older release or simply a version without this feature **it will reset your database**. If you ever want to go back you don't have any smart lists that contains the Virtual Tags.
- Noticed some slowdowns when a the resulting value is empty.

### To DO:
- Still no function, like substring, regex, etc.
- Have an option so that the caption can be set from a Virtual Tag from the software, instead of going the `ComicRack.ini` route. (You can kind of do it by changing the field under the thumbnails from Caption to your Virtual Tag.

### Syntax (spaces added for clarity):
```
So the syntax is:
[ prefix { fieldName } suffix ]

For numbering:
[ prefix { fieldName:numberFormat } suffix ]

While using a custom field, just double up the curly brackets:
[ prefix {{ fieldName }} suffix ]
```

Here are some examples from the `ComicRack.ini` file:

**Format of eComic captions**
`[{format} ][{series}][ - {title}][ {volume}][ #{number}][ ({year}[/{month}])]`

**Same as above but with numbering format**
`[{format} ][{series}][ - {title}][ V{volumeonly:00000}][ #{numberonly:000} [of {count}]][ ({year}[/{month}])]`

**Export File Naming**
`[{format} ][{series}][ {volume}][ #{number}][ ({year}[/{month}])]`

You can embed a field inside another or even insert a reference to another Virtual Tag. **Just don't reference a tag inside itself, it will crash the program.** I did add a small protection so you can't save it or add it. 