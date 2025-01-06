How to make a level
===================

Getting started
---------------

### Overview

This tutorial explains how to make a basic level using the built-in Level Editor. At the time of this writing, the latest version of the game is 0.6.1, but the topics covered here can be applied on newer versions as well.

This is a quick practical introduction to the built-in Level Editor. You'll be able to make your own level in just a **few minutes**, but only with basic features like simple platforms and items. Advanced topics like custom scenery, new characters, scripting and bosses will be covered later.

> [!TIP]
> Prefer using the latest stable release of the Open Surge Engine to make a game.

![Welcome to the Level Editor!](/alemart/opensurge/wiki/img/editor-screenshot1.png)

### Level files

Level files are plain text files with .lev extension and with instructions written on it. They are stored in the **levels/** folder.

To begin our tutorial, open file **levels/empty.lev** using a simple text editor like Notepad. You'll see something like this:

```
// ...  
  
// header  
name "Empty Level"  
author "YOUR_NAME_HERE"  
license "CC-BY 3.0"  
version "1.0"  
requires "0.5.0"  
act 1  
theme "themes/waterworks.brk"  
bgtheme "themes/template.bg"  
spawn_point 128 9920  
music "musics/template.ogg"  
setup "Default Setup"  
players "Surge" "Neon"  
  
// ...
```

Save a copy of the file to **levels/hello.lev**.

Additionally, change the **name** field from "Empty Level" to "Hello".

> [!IMPORTANT]
> **Windows users:** if you're using Notepad, you must double quote the filename, so the program won't save your file as hello.lev.txt. You must type "hello.lev" instead of hello.lev. Make sure to save it to the **levels/** folder!

### Where is the levels/ folder?

On Microsoft Windows, **levels/** is stored in the game directory:

- it's in the same place where Open Surge (the executable) is located
- open the game directory and find the **levels/** folder there

On GNU/Linux, it may be:

- in the game directory (if you installed opensurge somewhere inside your $HOME)
- in the installation directory (if you've done a system-wide installation)
    - usually, this is /usr/share/games/opensurge/
    - this is a read-only directory! To save a new file, use a different location
- in $XDG_DATA_HOME/opensurge/
    - usually, this is ~/.local/share/opensurge/
    - this is a read-write directory
- using Flatpak or Snap? Read [this](https://github.com/alemart/opensurge/blob/master/README).

On macOS, the folder can be found:

- in the game bundle (inside Contents/Resources/)
- in ~/Library/opensurge2d/opensurge/
- you might also use the Unix installation folder (e.g., /usr/share/games/opensurge)

![An example: .lev files in the levels/ folder. Your actual setup may vary](/alemart/opensurge/wiki/img/levels-folder.png)

The Editor
----------

### Opening the Editor

Go to the Stage Selection screen (at the options menu) and choose the "Hello" level. After the level loads, press the F12 key to enter the level editor (remember to disable fullscreen, so you can easily follow this tutorial). If "Hello" doesn't show up in the list, check your .lev file. Please go back to the previous section and try again.

> [!TIP]
> You can edit almost every level by pressing F12 during the game. If you're editing an official level (i.e., the levels that come with the game), do **NOT** save your changes. This operation is irreversible!

![Options screen: entering the Stage Select](/alemart/opensurge/wiki/img/stage-select.png)

### Basic usage

The editor basically works with two types of elements: bricks and entities. Basically a brick is a reusable scenario piece. An entity is something that you can put in your level, such as: a spring, a collectible or a baddie. Entities are created with [SurgeScript](http://docs.opensurge2d.org) (scripting for games; this is covered later).

To play with the Level Editor, use the mouse to place objects on the screen and the directional arrow keys to move the camera. Now, press 1 to open the brick palette or 2 to open the entity palette. Choose the item you want to place on the level and have fun!

> [!TIP]
> - press F1 to see a table containing all commands you need to make a level
> - press Ctrl+S to save your level
> - when placing a brick on the level, you'll see many properties on the top bar of the editor (such as: type, behavior, size, etc.). These are explained in the [Bricksets](bricksets) article

![Brick palette](/alemart/opensurge/wiki/img/editor-brick-palette.png)
![Entity palette](/alemart/opensurge/wiki/img/editor-entity-palette.png)

Creating your level
-------------------

### Enjoy creating!

This is where creativity comes in. Now you should make your level by placing bricks and entities on the screen. When you're done, press Ctrl+S to save your level.

For tips on how to create amazing levels, read our [Level Design Document](level-design).

### Next steps

Congratulations! You have created your first level! Level editing, however, is just the tip of the iceberg.

Open Surge is a **full game engine** that allows you to create many types of 2D games, including: platformers, shooting & racing games, arcades, and so on. You can really go wild with your creativity and build up anything. In order to continue your studies, go to [Introduction to Modding](introduction).

If you have any questions, feel free to ask on the community.

### A challenge

Open **themes/** folder and look for files with the .bg extension. These are level [Backgrounds](backgrounds) that are ready to be used in Open Surge. Pick one of them and replace the **bgtheme** field of the levels/hello.lev file. See what happens!

![Create amazing things!](/alemart/opensurge/wiki/img/editor-screenshot2.png)