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
   4. [Colored text](#colored-text)
   5. [Confirm Dialog](#confirm-dialog)
   6. [Other background](#other-background)
3. [Design Decisions](#design-decisions)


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
An `indexable` that holds the **minimal** `width` and `height` of the overlay.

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


    from additional_urwid_widgets import MessageDialog      # installed via pip
    import urwid                                            # installed via pip


    # Color schemes that specify the appearance.
    PALETTE = [
        ("highlight", "black",      "white"),
        ("blue_text", "light blue", ""),
        ("red_text",  "light red",  ""),
    ]


    class Test():
        def __init__(self):
            btn = urwid.Button("press 'enter'...", self.show_message_dialog)
            btn_attr = urwid.AttrMap(btn, "", "highlight")

            self.main_widget = urwid.Filler(btn_attr)

            self.loop = urwid.MainLoop(self.main_widget,
                                       palette=PALETTE,
                                       unhandled_input=self.keypress)

        def show_message_dialog(self, btn):
            text_1 = "Lorem ipsum dolor sit amet, consetetur sadips."
            text_2 = "Sed diam nonumy eirmod tempor invidunt ut lab."
            text_3 = "Magna aliquyam erat, sed diam voluptua at ver."

            cancel = urwid.Button("Cancel", self.show_main)
            ok = urwid.Button("OK", self.execute_logic)

            # insert example here

            self.loop.widget = msg_dialog

        def show_main(self, key=None):
            self.loop.widget = self.main_widget

        def execute_logic(self, key):
            # some logic

            self.show_main()

        def start(self):
            self.loop.run()

        def keypress(self, key):
            if key in ("q", "Q", "esc"):
                raise urwid.ExitMainLoop()


    test = Test()
    test.start()

To quit the test program, press **q**, **esc** or use **ctrl + c**.

## Minimal

    contents = [text_1, text_2, text_3]

    btns = [urwid.AttrMap(btn, "", "highlight")
            for btn in (cancel,)]
        
    size = (50, 7)

    msg_dialog = MessageDialog(contents, btns, size)

![Demonstration of example 'Minimal'](https://i.imgur.com/bawUAJP.png)

## With title

    contents = [text_1, text_2, text_3]

    btns = [urwid.AttrMap(btn, "", "highlight")
            for btn in (cancel,)]
        
    overlay_size = (50, 7)

    msg_dialog = MessageDialog(contents, btns, overlay_size,
                               title="Some title...")

![Demonstration of example 'With title'](https://i.imgur.com/wRFPFy2.png)

## Colored text

    contents = [text_1, ("blue_text", text_2), ("red_text", text_3)]

    btns = [urwid.AttrMap(btn, "", "highlight")
            for btn in (cancel,)]
        
    overlay_size = (50, 7)

    msg_dialog = MessageDialog(contents, btns, overlay_size)

![Demonstration of example 'Colored text'](https://i.imgur.com/tvW4vOz.png)

## Confirm Dialog

    contents = [text_1, text_2, text_3]

    btns = [urwid.AttrMap(btn, "", "highlight")
            for btn in (cancel, ok)]
        
    overlay_size = (50, 7)

    msg_dialog = MessageDialog(contents, btns, overlay_size)

![Demonstration of example 'Confirm Dialog'](https://i.imgur.com/IObKcv6.png)

## Other background

    contents = [text_1, text_2, text_3]

    btns = [urwid.AttrMap(btn, "", "highlight")
            for btn in (cancel,)]
        
    overlay_size = (50, 7)

    msg_dialog = MessageDialog(contents, btns, overlay_size,
                               background=self.main_widget)

![Demonstration of example 'Other background'](https://i.imgur.com/fhtc6A6.png)


***


# Design decisions

* Since an overlay that displays a brief message is often needed, this widget provides a basic implementation for that.