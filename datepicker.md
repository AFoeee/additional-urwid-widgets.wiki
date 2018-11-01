# datepicker

It seems that the python library 'urwid' does not include a datepicker (state of 2018). Therefore I wrote a (rudimentary) one.

***

## 'DatePicker' Constructor
The constructor looks a bit scary at the first glance, because I tried to allow as many adjustments as possible. Actually, it is not really complex.

### Mandatory parameters
* **`year`**: **_int_**  
1 to 9999.

* **`month`**: **_int_**  
1 to 12.

* **`day`**: **_int_**  
1 to respective end.

These values represent the date which will be selected right after the initialization.

### Optional parameters
* **`date_range`**: DatePicker.Range  
Limits the date pool depending on the enum value (_`ALL`_, _`ONLY_PAST`_ or _`ONLY_FUTURE`_).  
The initial date is always within this pool.

* **`month_names`**: **_indexable_**  
Expects something `indexable` with 13 `str` elements.  
The first element is ignored and only serves the purpose of making the index equal to the numeric representation of a month ('_January_' corresponds to '_1_', and so on).

* **`day_names`**: **_indexable_**  
Expects something `indexable` with 7 `str` elements.

* **`day_format`**: **_iterable_**  
The `DatePicker.DayFormat` values of the `iterable` are translated into columns of the day picker. For example, `[DatePicker.DayFormat.WEEKDAY, DatePicker.DayFormat.DAY_OF_MONTH]` may result in `Mi 31`.  
Allowed values are: _`DAY_OF_MONTH`_, _`DAY_OF_MONTH_TWO_DIGIT`_ and _`WEEKDAY`_.

* **`arrangement`**: **_DatePicker.Arrangement_**  
Defines how the individual pickers are arranged.  
Available values are: _`DAY_MONTH_YEAR`_, _`MONTH_DAY_YEAR`_ and _`YEAR_MONTH_DAY`_.

* **`key_modifier`**: **_KeyModifier_**  
Specifies a modifier that must be additionally pressed, so that the widget responds to a keystroke. That way the widget can be used in a `urwid.Pile` or similar, although `urwid.Pile` uses the arrow keys for navigation, too. For example, '_up_' becomes '_ctrl up_', and so on.  
Available values are: _`NONE`_, _`SHIFT`_, _`META`_, _`CTRL`_, _`SHIFT_META`_, _`SHIFT_CTRL`_, _`META_CTRL`_ and _`SHIFT_META_CTRL`_. 

* **`return_unused_navigation_keystroke`**: **_bool_**  
If the minimum has been reached and an attempt is made to select an even smaller value, the keystroke is not swallowed by the widget, but passed on. This allows other widgets to interpret it, but can result in losing the focus (which may not be a desirable behavior).

* **`year_jump_length`**: **_int_**  
The year picker is changed by this value when '_page up_' or '_page down_' is pressed.

* **`min_width_each_picker`**: **_int_**  
Minimum width for each picker.

* **`width_day_picker`**, **`width_month_picker`**, **`width_year_picker`**: **_iterable_**  
Expects one of the following structures: `[]`, `[int_width]` or `['weight', int_weight]`.  
See also parameter `widget_list` of [urwid.Columns](http://urwid.org/reference/widget.html#urwid.Columns), for additional information.

* **`space_between`**: **_int_**  
The space between each picker.

* **`year_align`**, **`month_align`**, **`day_align`**, **`top_align`**, **`bottom_align`**: **_str_**  
Text alignment mode – typically `'left'`, `'center'` or `'right'`

* **`top_covered`**, **`top_exposed`**, **`bottom_covered`**, **`bottom_exposed`**: **_iterable_**  
Expects an iterable like `["text", "palette_item_when_focus", "palette_item_when_off_focus"]`. Defines the color scheme of the bars depending on wheter the date picker widget has the focus or not, and the corresponding end is visible.  
`"text"` embraces UTF characters such as '_▲_' or '_▼_'.  
`"palette_item_when_focus"` and `"palette_item_when_off_focus"` can be `None` or a `str` that corresponds to a palette entry.

* **`highlight`**: **_iterable_**  
Expects an iterable like `["palette_item_when_focus", "palette_item_when_off_focus"]`. Defines the color scheme of the display part depending on wheter the date picker widget has the focus or not.  
`"palette_item_when_focus"` and `"palette_item_when_off_focus"` can be `None` or a `str` that corresponds to a palette entry.

***
## Enumerations
### KeyModifier
* Available values are: _`NONE`_, _`SHIFT`_, _`META`_, _`CTRL`_, _`SHIFT_META`_, _`SHIFT_CTRL`_, _`META_CTRL`_ and _`SHIFT_META_CTRL`_.

### DatePicker.Arrangement

### DatePicker.DayFormat

### DatePicker.Range


***

## Example
The stand alone example can also be executed and already includes an example application.  
In the event that this code is a bit too complex, here are also some minimal examples.

### default

### 

***

## Implementation Details