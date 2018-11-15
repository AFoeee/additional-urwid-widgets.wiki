Wraps [`urwid.Columns`](http://urwid.org/reference/widget.html#columns) to make it selectable.

![Demonstration of SelectableRow](https://i.imgur.com/DxwUXHL.png)

This class has been slightly modified, but essentially corresponds to [this class posted on stackoverflow](  
https://stackoverflow.com/questions/52106244/how-do-you-combine-multiple-tui-forms-to-write-more-complex-applications#answer-52174629).  


***


# Examples

## Template

The following examples focus on the creation of `SelectableRow`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from additional_urwid_widgets import SelectableRow        # installed via pip
    import urwid                                              # installed via pip

    selectable_row = # insert example here

    loop = urwid.MainLoop(urwid.Filler(selectable_row, "top"))
    loop.run()

To quit the test program, use `ctrl + c`.

## Minimal
    SelectableRow(["col1", "col2", "col3", "col4"])

## Other alignment
    SelectableRow(["col1", "col2", "col3", "col4"], 
                  align="center")


***


# Implementation

## Constructor

### Mandatory parameters

* **`contents`**: _list_like_object_  
The elements are translated into [`urwid.Text`](http://urwid.org/reference/widget.html#text) widgets, which form the contents of the columns.

### Optional parameters

* **`align`**`= "left"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`

* **`on_select`**`= None`: _callable_ / _None_  
A hook which defines the behavior that is executed when `enter` is pressed.


***


## Methods

* **`set_contents(contents)`** -> _None_  
Replaces the current content with a new one. See constructor parameter `contents`.
  * **`contents`**: _list_like_object_
