# Introduction

**Mouse Axis Lock** is an [AutoIt](https://www.autoitscript.com/site/) script which locks your mouse in a vertical or horizontal direction. This helps keep the mouse fairly steady when combing hair particles in Blender.

This can also be used in any application where you need to keep the mouse moving almost exactly up/down or left/right. (It's not perfect -- AutoIt can't latch onto Windows perfectly, so there's a bit of mouse wiggle. That said, it's pretty good for most applications.)

This AutoIt script is intended to be called by [AutoHotKey](https://www.autohotkey.com) or by a Blender add-on.

# Installation

1. Assuming you have AutoIt and AutoHotKey already installed on your system, move the `mouse_axis_lock.au3` file inside Blender's `\scripts\addons\` directory, e.g. `C:\Programs\blender\2.93\scripts\addons\`.
2. To run this via a keyboard hotkey when using Blender, put the following code in your AutoHotKey script. Obviously, change the file paths to reflect the real location of this script:

`     #IfWinActive ahk_class GHOST_WindowClass ; Blender`
     `{`
          `!^u:: 				; Mouse Axis Lock - up/down`
          `Run "C:\Program Files (x86)\AutoIt3\AutoIt3.exe" "C:\Programs\blender\2.93\scripts\addons\mouse_axis_lock.au3" "U"`
          `return`

          `!^l:: 				; Mouse Axis Lock - left/right`
          `Run "C:\Program Files (x86)\AutoIt3\AutoIt3.exe" "C:\Programs\blender\2.93\scripts\addons\mouse_axis_lock.au3" ; If we don't send a parameter, it locks left/right`
          `return`
     `}`
     `#IfWinActive`

