An [`urwid`](http://urwid.org/index.html) widget, which wraps [`urwid.Columns`](http://urwid.org/reference/widget.html#columns) to make it selectable.

![Demonstration of SelectableRow](https://i.imgur.com/DxwUXHL.png)

This class has been slightly modified, but essentially corresponds to this [class posted on stackoverflow.com](  
https://stackoverflow.com/questions/52106244/how-do-you-combine-multiple-tui-forms-to-write-more-complex-applications#answer-52174629).  


***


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


***


# Examples

## Minimal
    SelectableRow(["col1", "col2", "col3", "col4"])

## Other alignment
    SelectableRow(["col1", "col2", "col3", "col4"], 
                  align="center")