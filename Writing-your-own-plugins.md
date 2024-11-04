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
01001000 01100101 01101100 01110000 00100000 01101101 01100101 00100000 00101101 00100000 01110100 01101000 01100101 00100000 01100010 01100101 01110010 01110010 01101001 01100101 01110011 00100000 01100001 01110010 01100101 00100000 01110100 01100001 01101011 01101001 01101110 01100111 00100000 00101010 01000010 01111100 01000101 01111100 01010010 01111100 01010010 01111100 01011001 00100000 01010100 01111100 01001001 01111100 01001101 01111100 01000101 00101010 00100000 01100111 01100001 01101000 00101101 00101010 01000010 01111100 01000101 01111100 01010010 01111100 01010010 01111100 01001001 01111100 01000101 01111100 01010011 00100000 01000001 01111100 01010010 01111100 01000101 00100000 01010100 01111100 01001000 01111100 01000101 00100000 01000010 01111100 01000101 01111100 01010011 01111100 01010100 00101010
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
        if IN == 'Init': #Leave the three system commands and 'Init' command - the 'Init' is used for initialisation.
            return([['Berrytown, hell yeah!'], '\'TMAS\' initialised']) #Return what response you want on the screen as the first element, and then the second as the console response.
        if IN == 'goober me timbers':
            return([Berry(), 'Have a nice day!'])
        else: #remember to add a sinkhole for unrecognised commands
            return([[], ''])
def Berry(): #Internal functions are stored outside of the class
    with open('TMAS\Berry_info.txt', 'r') as FH: #Remember, the path of the 'main.py' is in GFMS2\resources.
        return(FH.read().split('\n'))
```
### Expected Output
```
   ____   _____   __  __   ____    ____
  / ___| |  ___| |  \/  | / ___|  |___ \                                                                                        LAST REFRESH
 | |  _  | |_    | |\/| | \___ \    __) |                                                                                        04 NOV 2024
 | |_| | |  _|   | |  | |  ___) |  / __/                                                                                               13:23
  \____| |_|     |_|  |_| |____/  |_____|
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
Tab Page: 1                            █ Current Tab: TMAS
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
1. home                                █ Berries are amazing.
2. logger                              █ JOIN THE BERRIES.
3. TMAS                                █ 01001000 01100101 01101100 01110000 00100000 01101101 01100101 00100000 00101101 00100000 01110100
                                       █ 01101000 01100101 00100000 01100010 01100101 01110010 01110010 01101001 01100101 01110011 00100000
                                       █ 01100001 01110010 01100101 00100000 01110100 01100001 01101011 01101001 01101110 01100111 00100000
                                       █ 00101010 01000010 01111100 01000101 01111100 01010010 01111100 01010010 01111100 01011001 00100000
                                       █ 01010100 01111100 01001001 01111100 01001101 01111100 01000101 00101010 00100000 01100111 01100001
                                       █ 01101000 00101101 00101010 01000010 01111100 01000101 01111100 01010010 01111100 01010010 01111100
                                       █ 01001001 01111100 01000101 01111100 01010011 00100000 01000001 01111100 01010010 01111100 01000101
                                       █ 00100000 01010100 01111100 01001000 01111100 01000101 00100000 01000010 01111100 01000101 01111100
                                       █ 01010011 01111100 01010100 00101010
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
                                       █
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
PREV_CMD: goober me timbers
Have a nice day!
CMD:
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