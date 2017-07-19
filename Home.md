# Welcome to the Tail4Windows Wiki!

### Pattern util
The first version of Tail4Windows had the advantage of the FileManager. This allowed any user to make arbitrary settings for log files. The disadvantage was that the FileManager did not work for dynamically created log files, for example files with a time stamp in the name. The new version of Tail4Windows confers this disadvantage!

At first, create a new entry in FileManager, setup all settings you want. Now press the pattern button.

![Tail4Windows FileManager](https://virtual-studios.de/tail4wnd/t4w_fm1.jpg)

The define search pattern window comes up. Here you can define a static part and the dynamic part of the name of your log file.

![Tail4Windows pattern util](https://virtual-studios.de/tail4wnd/t4w_pattern_wnd.jpg)

To define the static part, press Add Part, select all parts you need with the mouse. The numbers in the left corner, shows you, how long is the static part. If you are finish, press OK.

![Tail4Windows select part](https://virtual-studios.de/tail4wnd/t4w_select_part.jpg)

In the result box, you get a preview of your work. Now add the dynamic part of the name of your log file. Press Add Pattern button. Here you can select a predefined pattern or you put your own pattern in the text box. If it is a Regex expression, please do not forget to confirm it! When you are finish, press OK.

![Tail4Windows pattern](https://virtual-studios.de/tail4wnd/t4w_pattern.jpg)

That's all, save your work and save all settings in FileManager. Please do not forget to activate "_Use pattern_" in FileManager. Now, Tail4Windows open always the right and current log file, also dynamically created files.

![Tail4Windows pattern result](https://virtual-studios.de/tail4wnd/t4w_pattern_result.jpg)

**_Hint_**: When you have your own patterns, you can add it to Tail4Windows, see [Add custom patterns to Tail4Windows](https://github.com/tualatin/tailforwindows/wiki#add-custom-patterns-to-tail4windows)
### Add custom patterns to Tail4Windows
If you want to add your own place holder or regex item, you have to edit the file _DefaultPatterns.xml_. There you will find some predefined patterns. Look at the current structure of such an entry.

A place holder item:

    <Pattern>
      <patternString>??-??-????</patternString>
      <isRegex/>
    </Pattern>

A Regex item:

    <Pattern>
      <patternString>\d{4}-\d{2}-\d{2}</patternString>
      <isRegex>True</isRegex>
    </Pattern>

It is best to simply copy an existing entry and insert it into _DefaultPatterns.xml_. Change the new pattern with your custom settings, when you are finish save all changes!

When you open the FileManager now and click pattern button, your new entry will shown in the pattern list. You can also change the order of the patterns.

### SmartWatch
![Tail4Windows extras](https://virtual-studios.de/tail4wnd/t4w_extras1.jpg)

SmartWatch is implemented and works like a charm. But at the moment I have no time to write a Wiki for this. Sorry, so it is coming soon...

### Bookmarks
A Bookmark is like a marker. You can mark a certain log line, to find it easily again.

**How to add/delete a Bookmark**

When you click with the left mouse button on the very left margin, you mark this log line with a Bookmark, see picture

![Tail4Windows Bookmark](https://virtual-studios.de/tail4wnd/t4w_addbookmarks1.jpg)

To delete a Bookmark, click with the left mouse button on the Bookmark symbol. When you insert a lot of Bookmarks and you want all delete, press the right mouse button on a Bookmark symbol. A context menu will shown with _Delete all Bookmarks_.

![Tail4Windows delete all Bookmarks](https://virtual-studios.de/tail4wnd/t4w_deletebookmarks1.jpg)

**How to search/find a bookmarked log line**

To find a bookmarked log line, open the search window, CTRL+F _[see Shortcuts](https://github.com/tualatin/tailforwindows/wiki#important-short-cuts)_. Enable _search Bookmarks_, now you have two options
* count all bookmarked log lines
* find all bookmarked log lines (press **F3** to jump to the next result)

![Tail4Windows search bookmarks](https://virtual-studios.de/tail4wnd/t4w_searchbookmarks.jpg)

### Selection modes
Tail4Windows know three different modes of selection:
1. Single line
2. Multi line
3. Single word/sentence

To copy a whole single line, select a certain log line in Tail4Windows and copy the content into the clipboard of Windows, CTRL+C.

To copy the content of more lines into the clipboard, press the left mouse button and drag to the desire line. Tail4Windows show you a selection rectangle, when you are finish, release the mouse button and copy the content.

![Tail4Windows multi selection](https://virtual-studios.de/tail4wnd/t4w_multiselection.jpg)

When you are only interested on a single word or sentence, than double click into a log line. Tail4Windows change this line and you can mark single words or a sentence.

![Tail4Windows single word/sentence selection](https://virtual-studios.de/tail4wnd/t4w_singleword.jpg)

### Custom log line limit
The new version of Tail4Windows support a limitation of log lines to be displayed. In the Extras tab of the Options dialog you can find this setting. In the UI the minimum number is 50.000 lines. If you want a custom value, close Tail4Windows and open the config file _TailForWin.exe.Config_. Edit option `<add key="LogLineLimit" value="-1" />`, insert a number you want, save the config file and start Tail4Windows again. That's it.

**_Hint_**: _-1_ means a unlimited display of log lines.

### Logging
Tail4Windows creates daily log files in folder **logs**. If an error occurred, please send me the concerning log file, I will investigate the problem and fix it as soon as possible.

Some users wants to change the current log level of Tail4Windows. Open the file _log4net.xml_ in folder **Config**. The default log level is `INFO`, edit the following element

    <root>
      <level value="INFO" />
      ...
    </root>

You can set the following log level

* ALL
* DEBUG
* INFO
* WARN
* ERROR
* FATAL
* OFF

**_Hint_**: Tail4Windows deletes all log files older than 5 days. At the moment this behaviour is static and not configurable.

### Important short cuts
* **Ctrl+G** | `Go To Line` 
* **Ctrl+F** | `Find what`
* **Ctrl+O** | `Open file`
* **Ctrl+M** | `Open FileManager`
* **Ctrl+E** |`Clear TextEditor window`
* **Ctrl+R** | `Start tail`
* **Ctrl+S** | `Stop tail`
* **Ctrl+C** | `Copy line in TextEditor`
* **Ctrl+T** | `New tab window`
* **Ctrl+W** | `Close tab window`
* **T** | `Always on top on/off`
* **F** | `Filter on/off`
* **Ctrl+Alt+M** | `Minimize mainwindow`
* **F3** | `Searching forward`
* **MiddleMouse button over TailWindow** | `New tab windo`
* **MiddleMouse button over TabHeader** | `Close tab window`