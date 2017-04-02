# Welcome to the Tail4Windows Wiki!

### Pattern util

coming soon...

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

When you opens the FileManager now and click pattern button, your new entry will shown in the pattern list. You can also change the order of the patterns.

### SmartWatch

coming soon...

### Logging

Tail4Windows creates daily log files in folder **logs**. If an error occurred, please send me the concerning log file, I will investigate the problem and fix it as soon as possible.

Some users wants to change the current log level of Tail4Windows. Open the file _log4net.xml_ in folder **Config**. The default log level is `INFO`, edit the following element

    <root>
      <level value="ALL" />
      <!-- <appender-ref ref="DebugAppender" /> -->
      <appender-ref ref="default-RollingFileAppender" />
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