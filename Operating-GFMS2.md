Now that you have the program, you should learn about operating it - after all, who'd want to have something they can't use?<br/>
This page will teach you about the three base system commands.
## 1. terminate
This command line, or anything that it is rewritten as in the [Config](https://github.com/gantnitsa/GFMS2/blob/66d526e3d32818cb7180025666852e96c92e2f77/B-GFMS2-v0-0-1/resources/Config) file (also see [[Configuring GFMS2]]) will end GFMS2 upon execution.
## 2. scroll
This command, or any variation in the config hereafter, scrolls the 'tab page' displaying available tabs on the left so if the tab count exceeds 30 it may allow you to view tabs beyond the 30th. To select the destination, type the page after a space.<br/>
For example, if you want to scroll to page 2:
```
scroll 2
```
> _There are checks installed to prevent scrolling to weird places._
## 3. switch
This command, or any variation set in the config file hereafter switches the tab to the one specified after the space - for example, if you want to access the logger program:
```
switch logger
```

***
> _Any other command will be passed onto the tab itself_