Wraps [`urwid.Overlay`](http://urwid.org/reference/widget.html#overlay) to show a message and expects a reaction from the user.

![Demonstration of SelectableRow1](https://i.imgur.com/LjsVDUV.png)

![Demonstration of SelectableRow2](https://i.imgur.com/CXUllTY.png)


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Mandatory parameters](#mandatory-parameters)
      2. [Optional parameters](#optional-parameters)
2. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [With title](#with-title)
   4. [Confirm Dialog](#confirm-dialog)
   5. [Other background](#other-background)


***


# Implementation

## Constructor

### Mandatory parameters

* **_`contents`_**: _iterable_  
The elements are translated into separate [`urwid.Text`](http://urwid.org/reference/widget.html#text) widgets.  

* **_`btns`_**: _list_like_object_  
The elements will get arranged in one row at the bottom of the overlay.

* **_`overlay_size`_**: _indexable_  
The `width` and `height` of the overlay.

### Optional parameters

* **_`contents_align`_**`= "left"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **_`space_between_btns`_**`= 2`: _int_  
The space between the buttons at the bottom.

* **_`title`_**`= ""`: _str_  
The title of the overlay, which is embedded into the frame.

* **_`title_align`_**`= "center"`: _str_  
See parameter `contents_align`.

* **_`background`_**`= urwid.SolidFill("#")`: _some_flow_widget_  
The widget that is displayed below the overlay.

* **_`overlay_align`_**`= ("center", "middle")`: _indexable_  
An `indexable` that holds the horizontal and vertical alignments of the overlay.

* **_`overlay_min_size`_**`= (None, None)`: _indexable_  
An `indexable` that holds the minimal width and height of the overlay.

* **_`left`_**`= 0`: _int_  
Padding on the left hand side.

* **_`right`_**`= 0`: _int_  
Padding on the right hand side.

* **_`top`_**`= 0`: _int_  
Padding on the top.

* **_`bottom`_**`= 0`: _int_  
Padding on the bottom.


***


# Examples

## Template

The following examples focus on the creation of `MessageDialog`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from additional_urwid_widgets import SelectableRow        # installed via pip
    import urwid                                              # installed via pip

    # insert example here

    loop = urwid.MainLoop(urwid.Filler(selectable_row, "top"))
    loop.run()

To quit the test program, press **ctrl + c**.

## Minimal

## With title

## Confirm Dialog

## Other background
