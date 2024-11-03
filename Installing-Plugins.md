Say that you are not not satisfied with the base package and want more plugins - what do you do?<br/>
**Add plugins, of course!**<br/>
## Installing plugins
1. To install plugins, open the 'resources' folder. Then, opening the 'Plugins' file with text editor, make a newline and type in the name of your plugin.<br/>
_File: resources\Plugin_
```
home
logger
*new plugin name*
```
> _**Do not delete the top two plugins or alter them in any way - this will result in a catastrophe.**<br/>
Also, make sure that the plugin name has no spaces._
2. Then, add the plugin, inside its folder of the same name _(which it should've came with)_ into the 'resources' folder.
_File structure demo_
```
GFMS2
┖ f- Main.py
┖ d- resources
   ┖ f- Plugins
   ┖ f- Config
   ┖ d- home
   |  ┖ f- home.py
   ┖ d- logger
   |  ┖ f- logger.py
   ┖ d- new_plugin
      ┖ f- new_plugin.py
```
> _Note: d means directory, or folder, while f means file_
3. Working example
This example will cover the case in which you want to install a plugin - todos, into a base GFMS2 system.
_File structure_
```
GFMS2
┖ f- Main.py
┖ d- resources
   ┖ f- Plugins
   ┖ f- Config
   ┖ d- home
   |  ┖ f- home.py
   ┖ d- logger
   |  ┖ f- logger.py
   ┖ d- todos        ˥
      ┖ f- todos.py  ˩- download these
```
_File: resources\Plugins
```
home
logger
todos - this has been added
```
> _Obviously, don't put '- this has been added' into the file too._

***
Enjoy your plugins experience!