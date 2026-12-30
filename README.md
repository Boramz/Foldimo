<div align="center">

<img src="images/icon.png" width="96" height="96" alt="">

# Foldimo

**See your folders as a map**

**English** | [한국어](README.ko.md)

[<img src="badges/version.svg?v=0.1.4" alt="Version 0.1.4">](#version-log)
<img src="badges/windows.svg?v=0.1.4" alt="For Windows 10 and 11">
<img src="badges/size.svg?v=0.1.4" alt="File size">
[<img src="badges/license.svg?v=0.1.4" alt="License: free for individuals">](LICENSE.txt)

[<img src="https://img.shields.io/github/stars/Boramz/Foldimo?style=for-the-badge&label=Stars&labelColor=555&color=ffd257" alt="GitHub stars">](https://github.com/Boramz/Foldimo/stargazers)
<img src="https://hits.sh/github.com/Boramz/Foldimo.svg?style=for-the-badge&label=Visits&labelColor=555&color=156082" alt="Visits to this page">

[<img src="badges/store.svg?v=0.1.4" alt="Get Foldimo from Microsoft Store">](https://apps.microsoft.com/detail/9pnh95wcx2nk)
[<img src="badges/download.svg?v=0.1.4" alt="Download Foldimo.exe 0.1.4">](https://github.com/Boramz/Foldimo/raw/main/Foldimo.exe)
[<img src="badges/web.svg?v=0.1.4" alt="Open the web page">](https://boramz.github.io/Foldimo/)
[<img src="badges/problem.svg?v=0.1.4" alt="Report a problem or share an idea">](https://github.com/Boramz/Foldimo/issues)
[<img src="badges/coffee.svg?v=0.1.4" alt="Buy me a coffee">](https://buymeacoffee.com/Boramz)

![Foldimo with a folder map on the left and the files of one folder on the right](images/foldimo.png)

</div>

## Start

Get Foldimo from the [Microsoft Store](https://apps.microsoft.com/detail/9pnh95wcx2nk), which installs it without a Windows warning and keeps it up to date. Or use the single file:

1. Download [Foldimo.exe](https://github.com/Boramz/Foldimo/raw/main/Foldimo.exe) (<!--v-->0.1.4<!--/-->) and double-click it. There is nothing to install.
2. Windows may say "Windows protected your PC", because Foldimo is new. Choose "More info", then "Run anyway".

It needs 64-bit Windows 10 or 11.

<details><summary>Check that your download was not altered</summary>

Open PowerShell in the folder with the file and run `Get-FileHash Foldimo.exe`. For version <!--v-->0.1.4<!--/--> it shows:

    aafbdc28c7027bd8b48ad615f82265e8668961318be6e401edff6a168f8142f9

</details>

## What it does

- **Folder map:** open a folder and its subfolders branch out beside it.
- **Up to four folders** side by side, with Alt and click. Choose how they stand, resize and swap them, and drag files between them or onto the map.
- **Several folders at once:** select them on the map with Ctrl or Shift, and drag them to their new place.
- **Files in tabs by type,** or all in one list, bookmarks and undo.
- **Search by name,** and drag what you find to where it belongs.
- **Light or dark,** with your own colors for the map and the file list.
- **Jungle or castle:** pixel art around the edges, and a small dragon that walks along the bottom. Turn each on or off.
- **Nothing is replaced:** if a name is taken, the new file becomes "name (2)".
- **Private:** no account, and nothing is sent over the internet.

Do you like Foldimo? A star at the top of this page helps others find it, and you can [buy me a coffee](https://buymeacoffee.com/Boramz) if you want to say thanks. Foldimo stays the same for everyone, with or without a donation.

| ![Light mode with a pink map and a sky blue file list](images/light-colors.png) | ![Dark mode with a lavender map and a mint file list](images/dark-colors.png) |
|---|---|
| ![A jungle around the edges, with a toucan and a purple baby dragon](images/jungle.png) | ![A castle under a light sky, with a knight and a treasure chest](images/castle.png) |

## Version log

**0.1.4**
- Click a bookmark and the map opens from its drive down to the folder. Before, the map started at the bookmark itself.
- Bookmarks on the same drive open together on one map, and those you opened before stay open. Another drive gets its own tab.
- All your open tabs come back when you start Foldimo again. Before, it was only the last two.
- Drag tabs and bookmarks to put them in the order you like.
- With two or more folders side by side, buttons beside Sort by choose how they stand: above each other, side by side, two by two, or one large and two small. Click that last one again to move the large one around.
- Drag the gap between folders to resize them, and drag the number of one onto another to swap the two. Foldimo remembers the layout.
- Every file shows the sign of its type, in all tabs.
- In a narrow list the file name gets the room: first the time goes, then the size, then the date.

**0.1.3**
- Use search results directly: drag one onto the map, a file list or a bookmark to move or copy it there, or out to another program to copy it. The search window steps aside while you drag.
- Right-click a search result, or use Ctrl+C, Ctrl+X, F2 and Delete on it.
- While you drag anything, rest on a closed folder to open it, on a tab to go to it, or at the edge of the map to move the map along.
- Choose what happens to the names of the other folders when you open one: Hidden, Full or Cut, with the button Folder name. Cut keeps the beginning and the last word of a long name.
- A clearer top bar: what you can press is grey, and settings show their value between two buttons.
- Select several folders on the map with Ctrl or Shift and click, then drag one of them to move them all.
- Folders open side by side with Alt and click, or from the right-click menu. Before, it was Ctrl and click.
- A new All tab shows the folders and all files in one list, so you can see and select different types together.
- With a background on, folders and names have no boxes around them any more. The art fades softly around them instead.
- The file list no longer jumps back to a folder that you have just left.

**0.1.2**
- Two pixel art backgrounds, Jungle and Castle, for light and dark mode. They stay around the edges, at every window size.
- A purple baby dragon that walks, rests and breathes fire.
- The settings have three tabs: Theme and color, Background, Character.
- Safer: Foldimo no longer loads unknown program files that lie beside it, for example in Downloads. Please update for this.
- File names with hidden signs, which can make a program look like a picture, are shown as they are.

**0.1.1**
- Dark mode, and your own colors for the map and the file list, behind the gear. They replace the colors of the icon.
- An error while you resize the window no longer closes Foldimo.
- No separate title bar: the window buttons are in the line with the tabs.
- The version is always in view, at the top right.
- If Foldimo has to close because of an error, it writes down why.

**0.1.0**
- First version for everyone.

## License

Foldimo is not open source. It is free for individuals, also for your own work. Companies and other organizations need permission before rolling it out to their staff: ask under [Issues](https://github.com/Boramz/Foldimo/issues). Copying, changing or reselling it is not allowed. See [LICENSE.txt](LICENSE.txt), and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the parts made by others.
