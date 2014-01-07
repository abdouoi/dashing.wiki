I spend a lot of my time editing my Dashing dashboard over ssh so nano is my normal text editor. Unlike gedit there's no menu for forcing code markup colouring, which I find very helpful when editing the erb files for example. It is possible to get nano to use html colouring for these files. I'm assuming that you're working in a terminal. I'm using Ubuntu 13.10.

Navigate to the nano settings folder
```
cd /usr/share/nano
```
and copy the html.nanorc file to erb.nanorc
```
sudo cp html.nanorc erb.nanorc
```
This won't work by itself as the file type is included in this settings file so edit it
```
sudo nano erb.nanorc
```
and change the syntax setting to
```
syntax "erb" "\.erb$"
```
Quit saving your changes (Ctrl+X) and your erb files will now appear with html colouring.

You can find a large collection of nano colouring files (including Coffeescript) at https://github.com/serialhex/nano-highlight