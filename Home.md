# Welcome to the Tail4Windows Wiki!

* ### [Patterns](https://github.com/tualatin/tailforwindows/wiki#pattern-util)
* ### [Add custom patterns](https://github.com/tualatin/tailforwindows/wiki#add-custom-patterns-to-tail4windows)
* ### [What is SmartWatch](https://github.com/tualatin/tailforwindows/wiki#smartwatch)
* ### [Short cuts](https://github.com/tualatin/tailforwindows/wiki#important-short-cuts)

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