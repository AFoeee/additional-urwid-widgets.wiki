A [urwid.ListBox](http://urwid.org/reference/widget.html#urwid.ListBox) does not allow you to tell at a glance whether items are hidden due to limited space. Therefore I've added a bar at the top and bottom of the list box to indicate hidden elements.


***


## 'IndicativeListBox' constructor

### Mandatory parameters

* **`body`**: _list_like_object_ / _[urwid.ListWalker](http://urwid.org/reference/list_walkers.html#urwid.ListWalker)_  
Contains the list items and is simply passed to the wrapped `urwid.ListBox`.

### Optional parameters

* **`selected_position`**: _int_ / _[IndicativeListBox.Position](#indicativelistboxposition)_  
Specifies the initial position. If the specified position is invalid, the next valid position is selected.

* **`on_selection_change`**: _callable_ / _None_  
A hook which is triggered when the selection changes.

* **`initialization_is_selection_change`**: _bool_  
If `True`, the hook is executed right after the initialization and every time `set_body()` is called.

* **`key_modifier`**: _[KeyModifier](#keymodifier)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to a keystroke. That way the widget can be used in a `urwid.Pile` or similar, even though the other widget uses the same keys for navigation. For example, 'up' becomes 'ctrl up', and so on.

* **`return_unused_navigation_keystroke`**: _bool_  
If the list item at the top is selected and you navigate further upwards, the keystroke is normally not swallowed by the list box, but passed on. This allows other widgets to interpret it, but can result in losing the focus (which may not be a desirable behavior).

* **`top_align`**, **`bottom_align`**, **`placeholder_align`**: _str_  
Text alignment mode – typically `'left'`, `'center'` or `'right'`

* **`top_covered`**, **`top_exposed`**, **`bottom_covered`**, **`bottom_exposed`**, **`placeholder`**:  _indexable_  
Expects an iterable like `["text", "palette_item_when_focus", "palette_item_when_off_focus"]`. Defines the color scheme depending on wheter the widget has the focus or not.  
  * `"text"` embraces UTF characters such as '▲' or '▼'.  
  * `"palette_item_when_focus"` and `"palette_item_when_off_focus"` can be `None` or a `str` that corresponds to a palette entry.

* **`highlight_off_focus`**: _str_ / _None_  
If the corresponding list item has a different appearance defined while focused, the selected list item is usually only highlighted as long as the `urwid.ListBox` has the focus.  
This parameter defines a color scheme that highlights the selected list entry if the widget does not have the focus.


***


## Enumerations

### KeyModifier

Represents an additionally pressed key modifier.

* Values: **_`NONE`_**, **_`SHIFT`_**, **_`META`_**, **_`CTRL`_**, **_`SHIFT_META`_**, **_`SHIFT_CTRL`_**, **_`META_CTRL`_** and **_`SHIFT_META_CTRL`_**.

* **`prepend_to(key, separator=" ")`** adds the respective modifier before `key` and returns the result.

### IndicativeListBox.Position

These values can be passed to methods which select list items, instead of a concrete int.

* Values: **_`LAST`_**, **_`MIDDLE`_**, **_`RANDOM`_**


***


## Methods
* **`get_body()`**:  
Returns the `urwid.ListWalker` of the wrapped `urwid.ListBox`.

* **`body_length()`**:  
Convenience method, that returns the number of elements in the body as `int`.

* **`rearmost_position()`**:  
Convenience method that returns the the last valid index as `int`.  
If the body is empty, it returns '-1'.

* **`body_is_empty()`**:  
Convenience method, that returns `True` if the body contains no elements.

* **`position_is_valid(position)`**: _int_  
Convenience method, that returns `True` if the passed position is a valid index.

* **`get_item(position)`**: _int_  
Returns the list item at the specified position or `None` if there is no such item.

* **`get_first_item()`**, **`get_last_item()`**:  
Convenience method, that returns the corresponding list item or `None` if there is no such item.

* **`get_selected_item()`**:  
Returns the selected list item or `None` if the body is empty.

* **`get_selected_position()`**:  
Returns the selected position or `None` if the body is empty.

* **`first_item_is_selected()`**, **`last_item_is_selected()`**:  
Convenience method, that returns `True` if the corresponding list item is selected.

* **`set_body(body, *, alternative_position=None)`**: _list_like_object_ or _urwid.ListWalker_, _int_ or _[Position](#indicativelistboxposition)_ or _None_  
Swaps the old body with a new one. An attempt is made to keep the currently selected position. If not possible the nearest valid position is selected.
It is also possible to specify an alternative position. If this position is invalid, the nearest valid position is selected.
If `initialization_is_selection_change` was set in the constructor, this method triggers the hook `on_selection_change()`.

* **`select_item(position)`**: _int_ or _[Position](#indicativelistboxposition)_ 
Select the specified position. If the position is invalid, the nearest valid postion is selected.

* **`select_first_item()`**, **`select_last_item()`**:  
Convenience method, that selects the corresponding list item.



***


## Navigation

* '**up**' (**↑**) or '**down**' (**↓**) to move one line.

* '**page up**' or '**page down**' to move one list box length.

* '**home**' or '**end**' to jump to the corresponding end.

* The behavior can be changed by passing a `KeyModifier` so that in addition to the navigation keys a corresponding modifier must be pressed. See parameter `key_modifier` of the constructor.


***


## Examples
The stand alone example can also be executed and already includes an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

### Minimal

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_indicativelistbox import *
    import urwid

    ENTRIES = [urwid.Button(c) for c in "abcdefghijklmnopqrstuvwxyz"]

    PALETTE = [("reveal_focus", "black", "light cyan", "standout")]

    class TestApp(object):
        def __init__(self):
            # Wrap the list items into an 'urwid.AttrMap', so that they have an other appearance when focused.
            # Instead of an simple list-like object you can/should create a 'urwid.ListWalker'.
            body = [urwid.AttrMap(entry, None, "reveal_focus") for entry in ENTRIES]

            listbox = IndicativeListBox(body)
            
            self.loop = urwid.MainLoop(listbox,
                                       PALETTE)

        def start(self):
            self.loop.run()


    # run TestApp
    TestApp().start()

To quit the test program, use 'ctrl + c'.

![Demonstration of example 'Minimal'](https://i.imgur.com/21V1knh.png)

If there are not at least 3 rows, the placeholder is shown instead.  

![Demonstration of placeholder for 'Minimal'](https://i.imgur.com/Bbwh4z7.png)

### Styled

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_indicativelistbox import *
    import urwid

    ENTRIES = [urwid.Button(c) for c in "abcdefghijklmnopqrstuvwxyz"]

    PALETTE = [("reveal_focus",             "black",             "light cyan",   "standout"),
               ("ilb_barActive_focus",       "dark cyan",        "light gray"),
               ("ilb_barActive_off_focus",   "light gray",       "dark gray"),
               ("ilb_barInactive_focus",     "light cyan",       "dark gray"),
               ("ilb_barInactive_off_focus", "black",            "dark gray"),
               ("ilb_placeholder_focus",     "white,bold",       "dark red"),
               ("ilb_placeholder_off_focus", "white",            "dark red"),
               ("ilb_highlight_off_focus",   "black",            "dark cyan")]

    class TestApp(object):
        def __init__(self):
            # Wrap the list items into an 'urwid.AttrMap', so that they have an other appearance when focused.
            # Instead of an simple list-like object you can/should create a 'urwid.ListWalker'.
            body = [urwid.AttrMap(entry, None, "reveal_focus") for entry in ENTRIES]

            listbox = IndicativeListBox(body,
                                        top_covered=("ᐃ", "ilb_barActive_focus", "ilb_barActive_off_focus"),
                                        top_exposed=("───", "ilb_barInactive_focus", "ilb_barInactive_off_focus"), 
                                        bottom_covered=("ᐁ", "ilb_barActive_focus", "ilb_barActive_off_focus"), 
                                        bottom_exposed=("───", "ilb_barInactive_focus", "ilb_barInactive_off_focus"),
                                        placeholder=("Something went wrong!", "ilb_placeholder_focus", "ilb_placeholder_off_focus"))
            
            self.loop = urwid.MainLoop(listbox,
                                       PALETTE)

        def start(self):
            self.loop.run()


    # run TestApp
    TestApp().start()

To quit the test program, use 'ctrl + c'.

![Demonstration of example 'Styled'](https://i.imgur.com/EOE4uNT.png)

If there are not at least 3 rows, the placeholder is shown instead.  

![Demonstraion of placeholder for 'Styled'](https://i.imgur.com/JZPCO3x.png)

### Styled in context with other widgets

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_indicativelistbox import *
    import urwid

    ENTRIES = [urwid.Button(c) for c in "abcdefghijklmnopqrstuvwxyz"]

    PALETTE = [("reveal_focus",             "black",             "light cyan",   "standout"),
               ("ilb_barActive_focus",       "dark cyan",        "light gray"),
               ("ilb_barActive_off_focus",   "light gray",       "dark gray"),
               ("ilb_barInactive_focus",     "light cyan",       "dark gray"),
               ("ilb_barInactive_off_focus", "black",            "dark gray"),
               ("ilb_placeholder_focus",     "white,bold",       "dark red"),
               ("ilb_placeholder_off_focus", "white",            "dark red"),
               ("ilb_highlight_off_focus",   "black",            "dark cyan")]

    class TestApp(object):
        def __init__(self):
            # Wrap the list items into an 'urwid.AttrMap', so that they have an other appearance when focused.
            # Instead of an simple list-like object you can/should create a 'urwid.ListWalker'.
            body = [urwid.AttrMap(entry, None, "reveal_focus") for entry in ENTRIES]

            listbox = IndicativeListBox(body,
                                        key_modifier=KeyModifier.CTRL,
                                        return_unused_navigation_keystroke=False,
                                        top_covered=("ᐃ", "ilb_barActive_focus", "ilb_barActive_off_focus"),
                                        top_exposed=("───", "ilb_barInactive_focus", "ilb_barInactive_off_focus"), 
                                        bottom_covered=("ᐁ", "ilb_barActive_focus", "ilb_barActive_off_focus"), 
                                        bottom_exposed=("───", "ilb_barInactive_focus", "ilb_barInactive_off_focus"),
                                        placeholder=("Something went wrong!", "ilb_placeholder_focus", "ilb_placeholder_off_focus"),
                                        highlight_off_focus="ilb_highlight_off_focus")

            pile = urwid.Pile([urwid.Button("a button"),
                               urwid.BoxAdapter(listbox, 6),
                               urwid.Button("another button")])
            
            main_widget = urwid.Filler(pile, "top")

            self.loop = urwid.MainLoop(main_widget,
                                       PALETTE)

        def start(self):
            self.loop.run()


    # run TestApp
    TestApp().start()

Press additionally 'ctrl'.  
To quit the test program, use 'ctrl + c'.  

![Demonstraion of example 'Styled in context with other widgets'](https://i.imgur.com/83lf81k.png)
    

***


## Implementation

### design decisions

* If the selection changes and a callable was passed to the constructor, a hook is executed.
Optionally, the initialization and `set_body ()` can also be considered as a selection change.

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a `KeyModifier` can be passed. If so the widget will only  respond to the key stroke if the appropriate modifier is additionally pressed. ('up' -> 'ctrl up'.)

* `return_unused_navigation_keystroke` can be used to make scrolling more convenient, as the arrow keys can be held pressed without allowing the focus to move to the next widget.

* Every widget in `body` is wrapped in an `urwid.AttrMap`. That way off-focus highlighting is enabled.

* The highlighting in `urwid` is bound to the focus. This means that the selected item is only distinguishable as long as the widget has the focus.  
Therefore, the off-focus highlighting is implemented by temporarily change the color scheme of the selected item. This change is reversed as soon as the widget has the focus again, because then the regular highlighting takes effect.

* For convenience, invalid positions do not result in exceptions when selecting. Instead, the nearest valid position is used.  
Negative values result in 0. Too large values result in the last index.

* The bars indicating that some elements are currently out of view are really just `urwid.Text` widgets.

* The minimum requirement for `IndicativeListBox`are ate least 3 rows. These result from one line per bar and at least 1 line to display the list entries.  
If fewer lines are available, a placeholder is displayed instead.

* When the placeholder is displayed, all keystrokes are returned so that they can be interpreted by other widgets.

* The change of the appearance takes place in the `render ()` method. That way it is possible to respond dynamically to changes in the size of the terminal.

### Internal methods
* **`render(size, focus=False)`**: _iterable_, _bool_  
Has been overridden to perform the appearance update and add the bars.

* **`keypress(size, key)`**: _iterable_, _str_  
Has been overridden to interpret additional keys and, if necessary, to swallow unused keystrokes.

* **`_pass_to_original_widget(size, key)`**: _iterable_, _str_  
Passes keystrokes to the original `urwid.ListBox` and swaps unused ones if necessary.

* **`_get_nearest_valid_position(position)`**: _int_  
Expects a position or one of the values "last", "random", "middle".  
If the position is valid, it will be returned. If invalid, the nearest valid position will be returned.

* **`_reset_highlighting()`**:  
resets the highlighted list item to its original value.
