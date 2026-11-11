Hook Name		|Description            | Hook Interface (C# Plugins) 
------------------------|-----------------------|-----------------------
CreateBookList		|Create a User Script Smart List|ICreateBookList
ParseComicPath		|Book Path Parsers|IParseComicPath
Library			|Edit/Update Books Commands. (Runs on all library)|ILibrary
Editor			|Edit/Update Books Commands (Runs from the Info dialog)|IEditor
Books			|Edit/Update Books Commands (Runs from the Automation dialog)|IBooks
NewBooks		|Create New Books Commands|INewBooks
BookOpened		|Actions when Books are opened|IBookOpened
ReaderResized		|Actions when Reader is resized|IReaderResized
NetSearch		|Additional Search Providers|ISearch
ConfigScript		|Config script, must use the same key as another Hook|IConfig
Startup			|Actions when ComicRack starts|IStartup
Shutdown		|Actions when ComicRack shuts down|IShutdown
ComicInfoHtml		|Book Information Panels|IComicInfoHtml
ComicInfoUI		|Book Information Panels|IComicInfoUI
QuickOpenHtml		|Quick Open Panels|IQuickOpenHtml
QuickOpenUI		|Quick Open Panels|IQuickOpenUI
DrawThumbnailOverlay	|Custom Book Thumbnail Overlays|IDrawThumbnailOverlay