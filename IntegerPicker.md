Serves as a selector for integer numbers. 

![Demonstration of IndicativeListBox](https://camo.githubusercontent.com/777091efe54678ec43b5f08aa5e35f83f7ad0ba0/68747470733a2f2f692e696d6775722e636f6d2f323156316b6e682e706e67)


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Mandatory parameters](#mandatory-parameters)
      2. [Optional parameters](#optional-parameters)
   2. [Methods](#methods)
      1. [Internal methods](#internal-methods)
   3. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Controls](#controls)
3. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [Descending Order](#descending-order)
   4. [Display formatted value](#display-formatted-value)
   5. [Styled](#styled)
   6. [In context with other widgets](#In-context-with-other-widgets)
4. [Design Decisions](#design-decisions)


***

# Implementation

## Constructor

### Mandatory parameters

* **`value`**: _int_  
The initial value must be greater than or equal to `min_v` and less than or equal to `max_v`.

### Optional parameters

* **`position`**`= 0`: _int_ / _[IndicativeListBox.POSITION](#indicativelistboxposition)_  
Specifies the initial position. If the specified position is out of range, the next valid position is selected.

* **`on_selection_change`**`= None`: _callable_ / _None_  
A hook which is triggered when the selection changes.

* **`initialization_is_selection_change`**`= False`: _bool_  
If `True`, the hook is executed right after the initialization and every time `set_body()` is called.

* **`modifier_key`**`= MODIFIER_KEY.NONE`: _[MODIFIER_KEY](./MODIFIER_KEY)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to input. For example, `"up"` becomes `"ctrl up"`.  
That way the widget can be used in containers, even though those do use the same commands for navigation.

* **`return_unused_navigation_input`**`= True`: _bool_  
If the list item at the top is selected and you navigate further upwards, the input is normally not swallowed by the list box, but passed on so that other widgets can interpret it. This may result in transferring the focus.

* **`topBar_align`**`= "center"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **`topBar_endCovered_prop`**`= ("▲", None, None)`: _indexable_  
Defines the appearance of the bar at the top when the first item is **not** visible. There are two color schemes, depending on whether the widget has the focus or not.  
Expects an `indexable` like `("text", "palette_entry_when_focus", "palette_entry_when_off_focus")`.
  * `"text"` is modified via [`str.format()`](https://docs.python.org/3.4/library/stdtypes.html#str.format). That way `"{}"` is replaced by the number of hidden elements above the visible section.  
Of course, this can be ignored and characters like `"▼▲"`, `"ᐁᐃ"`, `"↓↑"`, `"⇩⇧"` or `"⬇⬆"` can be used instead.
  * `"palette_entry_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **`topBar_endExposed_prop`**`= ("───", None, None)`: _indexable_  
Defines the appearance of the bar at the top when the first item **is** visible. There are two color schemes, depending on whether the widget has the focus or not.  
Expects an `indexable` like `("text", "palette_entry_when_focus", "palette_entry_when_off_focus")`.
  * `"text"` markup to be displayed.  
  * `"palette_entry_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **`bottomBar_align`**`= "center"`: _str_  
See parameter `topBar_align`.

* **`bottomBar_endCovered_prop`**`= ("▼", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop` (applied to the bottom).

* **`bottomBar_endExposed_prop`**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endExposed_prop` (applied to the bottom).

* **`highlight_offFocus`**`= None`: _str_ / _None_  
Defines the color scheme of the selected list item when the widget does not have the focus. (Normally, the selection would only be highlighted as long as the widget has the focus.)  
Can be `None` or a `str` that corresponds to a palette entry.  

* **`placeholder`**`= urwid.Filler(urwid.Text("Not enough space to display this widget.", align="center"))`:  _some_flow_widget_  
If there is not enough space available to display the widget, this placeholder will be shown instead.  
The minimum requirements are three rows (one for each bar and at least one to display the list items).


## Methods

* **`get_body()`** -> _[urwid.ListWalker](http://urwid.org/reference/list_walkers.html#listwalker)_  
Returns the body of the wrapped [`urwid.ListBox`](http://urwid.org/reference/widget.html#listbox).

* **`body_len()`** -> _int_  
Convenience method, that returns the number of elements in the body.  
If the body is empty, it returns `0`.

* **`rearmost_position()`** -> _int_  
Convenience method, that returns the last valid index.  
If the body is empty, it returns `-1`.

* **`body_is_empty()`** -> _bool_  
Convenience method, that returns `True` if the body contains no elements.

* **`position_is_valid(position)`** -> _bool_  
Convenience method, that returns `True` if the passed position is a valid index.
  * **`position`**: _int_

* **`get_item(position)`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_ / _None_  
Returns the list item at the specified position or `None` if there is no such item.
  * **`position`**: _int_

* **`get_first_item()`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_ / _None_  
Convenience method, that returns the first list item or `None` if the body is empty.

* **`get_last_item()`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_ / _None_  
Convenience method, that returns the last list item or `None` if the body is empty.

* **`get_selected_item()`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_ / _None_  
Returns the selected list item or `None` if the body is empty.

* **`get_selected_position()`** -> _int_ / _None_  
Returns the selected position or `None` if the body is empty.

* **`first_item_is_selected()`** -> _bool_  
Convenience method, that returns `True` if the first list item is selected.

* **`last_item_is_selected()`** -> _bool_  
Convenience method, that returns `True` if the last list item is selected.

* **`set_body(body, *, alternative_position=None)`** -> _None_  
Swaps the old body with a new one.  
An attempt is made to keep the currently selected position. If not possible the nearest valid position is selected.  
It's also possible to specify an alternative position. If this position is out of range, the nearest valid position is selected.  
If `initialization_is_selection_change` was set in the constructor, this method triggers the `on_selection_change` hook.
  * **`body`**: _list_like_object_ / _[urwid.ListWalker](http://urwid.org/reference/list_walkers.html#listwalker)_
  * **`alternative_position`**: _int_ / _[IndicativeListBox.POSITION](#indicativelistboxposition)_ / _None_  

* **`select_item(position)`** -> _None_  
Select the specified position. If the position is out of range, the nearest valid postion is selected.
  * **`position`**: _int_ / _[IndicativeListBox.POSITION](#indicativelistboxposition)_

* **`select_first_item()`** -> _None_  
Convenience method, that selects the first list item.

* **`select_last_item()`** -> _None_  
Convenience method, that selects the last list item.

### Internal methods

* **`render(size, focus=False)`** -> _[urwid.Canvas](http://urwid.org/reference/canvas.html#canvas)_  
Has been overridden to perform the appearance update and add the bars.
  * **`size`**: _iterable_
  * **`focus`**: _bool_

* **`keypress(size, key)`** -> _str_ / _None_  
Has been overridden to interpret additional keys and, if necessary, swallow unused keystrokes.
  * **`size`**: _iterable_
  * **`key`**: _str_

* **`mouse_event(size, event, button, col, row, focus)`** -> _bool_  
Has been overridden to use the modified size. In addition, logic for the navigation via mouse was implemented.
  * **`size`**: _iterable_
  * **`event`**: _str_
  * **`button`**: _int_
  * **`col`**: _int_
  * **`row`**: _int_
  * **`focus`**: _bool_

* **`_pass_key_to_original_widget(size, key)`** -> _str_ / _None_  
Passes keystrokes to the original [`urwid.ListBox`](http://urwid.org/reference/widget.html#listbox) and, if necessary, swallows the result.
  * **`size`**: _iterable_
  * **`key`**: _str_

* **`_get_nearest_valid_position(position)`** -> _int_  
If the position is in range, it will be returned. If it is out of range, the nearest valid position will be returned.
  * **`position`**: _int_ / _[IndicativeListBox.POSITION](#indicativelistboxposition)_

* **`_reset_highlighting()`** -> None  
Resets the highlighted list item to its original value and causes the highlighting to be set again the next time `render()` is called.

## Variables

* **`on_selection_change`**`= None`: _callable_ / _None_  
See constructor parameter `on_selection_change`.

### Internal variables

* **`_initialization_is_selection_change`**: _bool_  
See constructor parameter `initialization_is_selection_change`.

* **`_modifier_key`**: _[MODIFIER_KEY](./MODIFIER_KEY)_  
See constructor parameter `modifier_key`.

* **`_return_unused_navigation_input`**: _bool_  
See constructor parameter `return_unused_navigation_input`.

* **`_top_bar`**: _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
A [`urwid.Text`](http://urwid.org/reference/widget.html#text) widget, which is wrapped in an [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap).

* **`_bottom_bar`**: _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
See variable `_top_bar`.

* **`_topBar_endCovered_markup`**: _str_  
The markup of the bar at the top when the first list item is **not** visible.

* **`_topBar_endCovered_focus`**: _dict_  
During the initialization of [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap), the value can be passed as non-dict. After initializing, its value can be manipulated by passing a `dict`.  
This is used to change the appearance of the bar at the top when the widget does **have** the focus.

* **`_topBar_endCovered_offFocus`**: _dict_  
This is used to change the appearance of the bar at the top when the widget does **not** have the focus.

* **`_topBar_endExposed_markup`**: _str_  
See variable `_topBar_endCovered_markup`.

* **`_topBar_endExposed_focus`**: _dict_  
See variable `_topBar_endCovered_focus`.

* **`_topBar_endExposed_offFocus`**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **`_bottomBar_endCovered_markup`**: _str_  
See variable `_topBar_endCovered_markup`.

* **`_bottomBar_endCovered_focus`**: _dict_  
See variable `_topBar_endCovered_focus`.

* **`_bottomBar_endCovered_offFocus`**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **`_bottomBar_endExposed_markup`**: _str_  
See variable `_topBar_endCovered_markup`.

* **`_bottomBar_endExposed_focus`**: _dict_  
See variable `_topBar_endCovered_focus`.

* **`_bottomBar_endExposed_offFocus`**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **`_highlight_offFocus`**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **`_last_focus_state`**: _bool_ / _None_  
Stores the last focus state to prevent that changing the terminal size deletes the original appearance of a list item when off focus highlighted.  
`None` represents the initialization value and indicates that an evaluation should be performed during rendering.

* **`_original_item_attr_map`**: _dict_ / _None_  
Stores the original appearance of the off focus highlighted list item.


***


# Controls

* **`up`** (**↑**) or **`down`** (**↓**) to move one row.  
Visible rows can also be **`left clicked`** to select them.

* **`page up/down`** or **`mouse wheel up/down`** to move one list box length.

* **`home`** or **`end`** to jump to the corresponding end.

* The behavior can be changed by passing a [`MODIFIER_KEY`](./MODIFIER_KEY) so that in addition to the navigation keys a corresponding modifier must be pressed. See constructor parameter `modifier_key`.


***


# Examples
The modules [`examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/examples) and [`stand_alone_examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/stand_alone_examples) include an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

## Template

The following examples focus on the creation of `IntegerPicker`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from additional_urwid_widgets import IntegerPicker, MODIFIER_KEY        # installed via pip
    import urwid                                                            # installed via pip

    # Color schemes that specify the appearance off focus and in focus.
    PALETTE = [("reveal_focus",              "black",             "white"),
               ("ip_display_focus",          "black",             "brown",   "standout"),
               ("ip_display_offFocus",       "white",             "black"),
               ("ip_barActive_focus",        "light gray",        ""),
               ("ip_barActive_offFocus",     "black",             ""),
               ("ip_barInactive_focus",      "dark gray",         ""),
               ("ip_barInactive_offFocus",   "black",             "")]

    # insert example here

    loop = urwid.MainLoop(urwid.Filler(ip, "top"),
                          PALETTE)
    loop.run()

To quit the test program, use `ctrl + c`.

## Minimal

    ip = IntegerPicker(0)

![Demonstration of example 'Minimal'](https://i.imgur.com/21V1knh.png)

## Descending Order

## Display formatted value

## Styled

## In context with other widgets


***


# Design decisions

* If the selection changes and a callable was passed to the constructor, a hook is executed.  
Optionally, the initialization and `set_body()` can also be considered as a selection change.

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a [`MODIFIER_KEY`](./MODIFIER_KEY) can be passed. If so the widget will only  respond to a navigation key stroke if the appropriate modifier is additionally pressed. (`up` -> `ctrl up`)

* `return_unused_navigation_keystroke` can be used to make scrolling more convenient, as the arrow keys can be held pressed down without allowing the focus to move to the next widget.

* Every widget in `body` is wrapped in an [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap). That way off-focus highlighting is enabled.

* The highlighting in `urwid` is bound to the focus. This means that the selected item is only distinguishable as long as the widget has the focus.  
Therefore, the off-focus highlighting is implemented by temporarily changing the color scheme of the selected item. This change is reversed as soon as the widget has the focus again, because then the regular highlighting takes effect.

* For convenience, positions that are out of range do not result in exceptions when selecting. Instead, the nearest valid position is used. (Negative values result in 0. Too large values result in the last index.)

* The bars indicating that some elements are currently out of view are really just [`urwid.Text`](http://urwid.org/reference/widget.html#text) widgets, that are wrapped in [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap).

* The minimum space for `IndicativeListBox` are at least 3 rows. These result from one line per bar and at least 1 line to display the list entries.  
If fewer lines are available, a placeholder is displayed instead.

* When the placeholder is displayed, all keystrokes are returned so that they can be interpreted by other widgets.

* The change of the appearance takes place in the `render()` method. That way it is possible to respond dynamically to changes in the size of the terminal.

* The procedure for determining which ends of the list are currently visible is a modification of `urwid.ListBox.ends_visible()`. The only real difference is that in addition the number of elements above/below the displayed section is calculated.