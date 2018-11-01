A [urwid.ListBox](http://urwid.org/reference/widget.html#urwid.ListBox) does not allow you to tell at a glance whether items are hidden due to limited space. Therefore I've added a bar at the top and bottom of the list box to indicate hidden elements.


***


## 'IndicativeListBox' constructor

### Mandatory parameters

* **`body`**: _list_like_object_ or _urwid.ListWalker_  

### Optional parameters

* **`selected_position`**: _int_  

* **`on_selection_change`**: _callable_  

* **`initialization_is_selection_change`**: _bool_  

* **`key_modifier`**: _[KeyModifier](#keymodifier)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to a keystroke. That way the widget can be used in a `urwid.Pile` or similar, even though `urwid.Pile` uses the arrow keys for navigation, too. For example, 'up' becomes 'ctrl up', and so on.

* **`return_unused_navigation_keystroke`**: _bool_  

* **`top_align`**, **`bottom_align`**, **`placeholder_align`**: _str_  

* **`top_covered`**, **`top_exposed`**, **`bottom_covered`**, **`bottom_exposed`**, **`placeholder`**:  _indexable_  

* **`highlight_off_focus`**: _str_ or None  



***


## Enumerations

### KeyModifier

Represents an additionally pressed key modifier.
* Values: **_`NONE`_**, **_`SHIFT`_**, **_`META`_**, **_`CTRL`_**, **_`SHIFT_META`_**, **_`SHIFT_CTRL`_**, **_`META_CTRL`_** and **_`SHIFT_META_CTRL`_**.

* **`prepend_to(key, separator=" ")`** adds the respective modifier before `key` and returns the result.


***


## Methods
* **`get_body()`**:  

* **`body_length()`**:  

* **`rearmost_position()`**:  

* **`body_is_empty()`**:  

* **`position_is_valid(position)`**: _int_  

* **`get_item(position)`**: _int_  

* **`get_first_item()`**:  

* **`get_last_item()`**:  

* **`get_selected_item()`**:  

* **`get_selected_position()`**:  

* **`first_item_is_selected()`**:  

* **`last_item_is_selected()`**:  

* **`set_body(body, *, alternative_position=None)`**: _list_like_object_ or _urwid.ListWalker_, _int_ or _None_  

* **`select_item(position)`**: _int_  

* **`select_first_item()`**:  

* **`select_last_item()`**:  



***


## Navigation

* '**up**' (**↑**) or '**down**' (**↓**) to move one line.

* '**page up**' or '**page down**' to move one list box length.

* '**home**' or '**end**' to jump to the corresponding end.

* 


***


## Examples
The stand alone example can also be executed and already includes an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

### Template



***


## Implementation

### design decisions

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a `KeyModifier` can be passed. If so the widget will only  respond to the key stroke if the appropriate modifier is additionally pressed. ('up' -> 'ctrl up'.)

* 

### Internal methods
* **`render(size, focus=False)`**: _iterable_, _bool_  


* **`keypress(size, key)`**: _iterable_, _str_  


* **`_pass_to_original_widget(size, key)`**: _iterable_, _str_  


* **`_get_nearest_valid_position(position)`**: _int_  


* **`_reset_highlighting()`**:  
