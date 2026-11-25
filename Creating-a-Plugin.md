Scripts are written in IronPython, which is a version of Python 2.7 with support for .NET, so you can use .NET Framework functions in additions to pythons.

I would start with the Samples located in the Script folder in the install location (Program Files), it covers basics. You can also check how certain plugin work. There is also the ComicRack Wiki, that you can access with the Wayback Machine ([Developing Scripts basics](https://web.archive.org/web/20170601170001/http://comicrack.cyolito.com:80/dokuwiki/doku.php?id=developer:developing_scripts_basics) & [Scripts API Reference](https://web.archive.org/web/20151017060541/http://comicrack.cyolito.com:80/dokuwiki/doku.php?id=developer:api))

You can also check the [ComicRack Guru](https://comicrack.baerentsen.space/Scripts/) page that has a guide for scripts and a whole lot more.

Scripts usually go into the `%appdata%\cYo\ComicRack Community Edition\Scripts` directory (or `Data\Scripts\` if ran from portable mode).

Some function are listed in the above wiki page, but also an additional source of functions you can use are directly in ComicRack. You can check the code for some more property and methods you can access. The functions is the Interface [IApplication](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Plugins/Automation/IApplication.cs) contains the commands that can be accessed by using `ComicRack.App`.

There seems to be also other Interface like [IBrowser](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Plugins/Automation/IBrowser.cs) (`ComicRack.Browser`), [IComicDisplay](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Engine/Display/IComicDisplay.cs) (`ComicRack.ComicDisplay`), [IOpenBooksManager](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Plugins/Automation/IOpenBooksManager.cs) (`ComicRack.OpenBooks`), the [MainWindow](https://github.com/maforget/ComicRackCE/blob/master/ComicRack/MainForm.cs) (`ComicRack.MainWindow`) & [IThemePlugin](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Plugins/Theme/IThemePlugin.cs) (`ComicRack.Theme`). **I haven't tested these, but based on the code they should all be available for scripts.**

>[!NOTE]
For theming plugins see the Dark Mode page [Dark Mode](../wiki/Dark-Mode). The `IThemePlugin` also implements `ITheme`, which contains the `ApplyTheme` function used for theming.

There is also the [ComicBook](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Engine/ComicBook.cs) & [ComicInfo](https://github.com/maforget/ComicRackCE/blob/master/ComicRack.Engine/ComicInfo.cs) class that contains more Properties than what is in the wiki and the samples, that you can use on a book object directly.

You can call use the `ScriptPath` variable to call the path where the script is located.

As for actually developing & debugging the scripts, your best bet is to use the [command line switches](../wiki/Command-Line-Switches) `-ssc` & `-dso` to have a script output and just print your debug info.

All the available Hooks are under [Valid Hooks](../wiki/Valid-Hooks), for more than what the Wiki lists.

If you want to use an IDE to debug there is a [page in the wiki](https://web.archive.org/web/20170601163502/http://comicrack.cyolito.com/dokuwiki/doku.php?id=developer:debugging) that tells how. Since IronPython is depreciated (Python 2 also), you will need older software Visual Studio 2017 & 2019 still support IronPython, I personally use 2017 since it seems to work better. Even then I have problems with some script that used to be able to debug easily, but now take an excruciating long time between each steps. It also seem that you have to run the script once before attaching it for the debugging to work correctly.

Also to create forms like in ComicVine Scrapper (because Visual Studio doesn't do it anymore). I have been using an old build of SharpDevelop (that I build myself) that still supported IronPython.

So I have been developing a new plugin from scratch [Amazon Scraper](https://github.com/maforget/ComicRack_AmazonScrapper) and because of all the caveats, what I did was just create a .NET framework 4.5 winform project and just load my form from the script and do all the work in Visual Studio 2022. So I can create forms easily, debug without much problems.

Depending on the complexity just a straight python script can be enough, but for more complex projects I suggest going to the more modern route, since all the tools available today don't support IronPython anymore.

> [!Note]
> The above only applies to IronPython plugins. A new native [.NET plugin](../wiki/.NET-plugin) type has been introduced that lets you create plugins using C# directly and do not need to use the same method I did with AmazonScraper.