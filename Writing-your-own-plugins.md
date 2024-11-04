_**Only** follow the instructions of this page if you want to pull your hair out - You have been warned._
# Do You Want to Write a Plugin?
In a plugin, you will be allotted one folder for storage, in which your plugin will also rest (see [[Installing Plugins]]), and the basic requirements of a plugin are quite simple.
## _Example plugin: TMAS_
See how the plugin name has been abbreviated? That's how its meant to be - short, concise, _**no spaces, and no weird punctuation**_. This plugin's full name is 'Tell Me About Strawberries'.<br/>
### So this should be the configuration:
File structure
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
   ┖ d- TMAS
      ┖ f- TMAS.py
      ┖ f- Berry_info.txt
```
resources\Plugins
```
home
logger
TMAS
```
Berry_info.txt
```
Berries are amazing.
JOIN THE BERRIES.
000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```
### The code:
resources\TMAS\TMAS.py
```python
#This code draws information from its neighbouring file, Berry_info.txt, and returns it to the user on the command of 'goober me timbers'
class TMAS: #Within the file, define an eponymous class - this is where your command parser will rest as a handler for the 'main.py'
    def __init__(self): #Add an __init__ for your class. All functions will be carried out as *handler*.*command*
        self.happy = 'happiness' #define your variables as self.*something* so the system does not mess up
    def CMD(self, IN:str, DTSYS:tuple): #Add a CMD function exactly as such. All system commands will be received here.
#The variables of CMD:
#1. IN: the command from the system
#2. DTSYS: the system datetime - the first element in such will be int(YYYYMMDD) and the second will be int(HHMM)
        if CMD == 'Init': #Leave the three system commands and 'Init' command - the 'Init' is used for initialisation.
            return([['Berrytown, hell yeah!'], '\'TMAS\' initialised']) #Return what response you want on the screen as the first element, and then the second as the console response.
        if CMD == 'goober me timbers':
            return(Berry(), 'Have a nice day!')
def Berry(): #Internal functions are stored outside of the class
    with open('TMAS\Berry_info.txt', 'r') as FH: #Remember, the path of the 'main.py' is in GFMS2\resources.
        return(FH.read().split('\n'))
```
### The Screen Explained:
The screen is the most important element you would need to know when writing plugins - it is returned to the system as the first element in the response:
```
return([*SCREEN CONTENT AS LIST OF STRINGS!!!*], '*Console response*')
            ┖-> here
```
_And it is finicky as hell._<br/>
**The things you'll need to remember**
1. For each element in the returned list, there will be a newline
2. The '\n' character will also make a newline
3. If the length of the current row exceeds 99, there will be a newline
> _Remember, only the first 30 rows of the screen output will be displayed._

***
_Good Luck Debugging!_