It seems that the python library [`urwid`](http://urwid.org/index.html) does not include a date picker (state of 2018). Therefore I wrote a (rudimentary) one.

![Demonstration of DatePicker](https://i.imgur.com/ngppRFF.png)


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Mandatory parameters](#mandatory-parameters)
      2. [Optional parameters](#optional-parameters)
   2. [Enumerations](#enumerations)
      1. [DatePicker.DAY_FORMAT](#datepickerday_format)
      2. [DatePicker.PICKER](#datepickerpicker)
      3. [DatePicker.RANGE](#datepickerrange)
   3. [Methods](#methods)
      1. [Internal methods](#internal-methods)
   4. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Controls](#controls)
3. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
4. [Design Decisions](#design-decisions)


***


# Implementation

## Constructor

### Mandatory parameters

* **`year`**: _int_  
1 to 9999.

* **`month`**: _int_  
1 to 12.

* **`day`**: _int_  
1 to respective end.

These values represent the date which will be selected right after the initialization. If this date is invalid, a `ValueError` is thrown.

### Optional parameters

* **`date_range`**`= DatePicker.Range.ALL`: _[DatePicker.Range](#datepickerrange)_  
Limits the date pool. The initial date is always within this pool.

* **`month_names`**`= calendar.month_name`: _indexable_  
Expects something `indexable` with 13 `str` elements.  
The first element is ignored and only serves the purpose of making the index equal to the numeric representation of a month. ('January' corresponds to '1', and so on.)

* **`day_names`**`= calendar.day_abbr`: _indexable_  
Expects something `indexable` with 7 `str` elements.

* **`day_format`**`= (DatePicker.DayFormat.WEEKDAY, DatePicker.DayFormat.DAY_OF_MONTH)`: _iterable_  
The [`DatePicker.DayFormat`](#datepickerdayformat) values of the `iterable` are translated into columns of the day picker.  
For example, `[DatePicker.DayFormat.WEEKDAY, DatePicker.DayFormat.DAY_OF_MONTH]` may result in `Sa 9`.  

* **`arrangement`**`= DatePicker.Arrangement.DAY_MONTH_YEAR`: _[DatePicker.Arrangement](#datepickerarrangement)_  
Defines how the individual pickers are arranged.

* **`key_modifier`**`= KeyModifier.CTRL`: _[KeyModifier](../keymodifier)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to a keystroke. For example, `"up"` becomes `"ctrl up"`.  
That way the widget can be used in containers, even though those do use the same keys for navigation.

* **`return_unused_navigation_keystroke`**`= False`: _bool_  
If the minimum value of a picker has been reached and an attempt is made to select an even smaller value, the keystroke is not swallowed by the widget, but passed on. This allows other widgets to interpret it, but can result in losing the focus (which may not be a desirable behavior).

* **`year_jump_length`**`= 50`: _int_  
The year picker is changed by this value when `"page up"` / `"page down"` (+ modifier) is pressed.

* **`min_width_each_picker`**`= 9`: _int_  
Minimum width for each picker.

* **`width_year_picker`**`= ("weight", 1)`: _iterable_  
Expects one of the following structures: `[]`, `[int_width]` or `['weight', int_weight]`.  
See also parameter `widget_list` of [`urwid.Columns`](http://urwid.org/reference/widget.html#urwid.Columns), for additional information.

* **`width_month_picker`**`= ("weight", 1)`: _iterable_  
See parameter `width_year_picker`.

* **`width_day_picker`**`= ("weight", 1)`: _iterable_  
See parameter `width_year_picker`.

* **`space_between`**`= 2`: _int_  
The space between each picker.

* **`year_align`**`= "center"`: _str_  
Text alignment mode – typically `'left'`, `'center'` or `'right'`

* **`month_align`**`= "center"`: _str_  
See parameter `year_align`.

* **`day_align`**`= "center"`: _str_  
See parameter `year_align`.

* **`top_align`**`= "center"`: _str_  
See parameter `year_align`.

* **`top_covered`**`= ("▲", None, None)`: _indexable_  
Defines the appearance of the bar depending on whether the corresponding picker has the focus or not.  
Expects an `indexable` like `("text", "palette_item_when_focus", "palette_item_when_off_focus")`.
  * `"text"` embraces characters such as `"▲"`, `"ᐃ"`, `"↑"`, `"⇧"`, `"⬆"` or  `"▼"`, `"ᐁ"`, `"↓"`, `"⇩"`, `"⬇"`.  
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **`top_exposed`**`= ("───", None, None)`: _indexable_  
See parameter `top_covered`.

* **`bottom_align`**`= "center"`: _str_  
See parameter `year_align`.

* **`bottom_covered`**`= ("▼", None, None)`: _indexable_  
See parameter `top_covered`.

* **`bottom_exposed`**`= ("───", None, None)`: _indexable_  
See parameter `top_covered`.

* **`highlight`**`= (None, None)`: _indexable_  
Defines the color scheme of the display part depending on whether the corresponding picker has the focus or not.  
Expects an `indexable` like `("palette_item_when_focus", "palette_item_when_off_focus")`.
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.


***


## Enumerations

### DatePicker.DAY_FORMAT

These values are passed to the constructor parameter `day_format` and translate into columns of the day picker.

###### Enum values:

* **_`DAY_OF_MONTH`_**`= 1`  
A numerical value that represents the day of the month.

* **_`DAY_OF_MONTH_TWO_DIGIT`_**`= 2`  
See enum value `DAY_OF_MONTH` with the difference that single-digit numbers are padded with a leading zero.

* **_`WEEKDAY`_**`= 3`  
One of the days of the week, as defined by the constructor parameter `day_names`.

### DatePicker.PICKER

These values are passed to the constructor parameter `columns` to define the arrangement of the pickers.  

###### Enum values: 

* **_`YEAR`_**`= 1`  
Is replaced with a reference to the actual year picker.

* **_`MONTH`_**`= 2`  
See enum value `YEAR`.

* **_`DAY`_**`= 3`  
See enum value `YEAR`.

### DatePicker.RANGE

These values are passed to the constructor parameter `date_range` to limit the date pool.

###### enum values:

* **_`ALL`_**`= 1`  
From `0001-01-01` to `9999-12-31`.

* **_`ONLY_PAST`_**`= 2`  
From `0001-01-01` to initial date.

* **_`ONLY_FUTURE`_**`= 3`  
From initial date to `9999-12-31`.


***


## Methods

* **`get_date()`** -> _datetime.date_  
Returns a `datetime.date` object.

* **`set_date(year, month, day)`** -> _None_  
If the passed date is valid, it is selected. Otherwise, a `ValueError` is thrown.  
A date that is out of range is also invalid.
  * **`year`**: _int_
  * **`month`**: _int_
  * **`day`**: _int_

## Internal methods

* **`_generate_item(cols, *, align="center")`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
Returns a list item, which is used in the day picker and month picker.
  * **`cols`**: _list_like_object_
  * **`align`**: _str_ 

* **`_generate_months(start=1, end=12)`** -> _list_  
Returns a list of month items.
  * **`start`**: _int_
  * **`end`**: _int_

* **`_generate_days(year, month)`** -> _list_   
Returns a list of day items. The appearance depends on the parameter `day_format`.
  * **`year`**: _int_
  * **`month`**: _int_

* **`_year_has_changed(previous_year, current_year)`** -> _None_  
Every time the year is changed, this method is called. It checks whether a shortened month list has to be set in the month picker and updates the day picker.
  * **`previous_year`**: _int_ / _None_
  * **`current_year`**: _int_ / _None_

* **`_month_has_changed(previous_position, current_position, *, previous_year=None)`** -> _None_  
Every time the month is changed, this method is called. It updates the day picker.  
The parameter `previous_year` is used when called from the method `_year_has_changed()`.
  * **`previous_position`**: _int_ / _None_
  * **`current_position`**: _int_ / _None_
  * **`previous_year`**: _int_ / _None_


***


# Controls

* By default, the modifier '**ctrl**' must be used in combination with the navigation keys so that the widget responds.

* '**up**' (**↑**) or '**down**' (**↓**) to move one _step_length_.

* '**page up**' or '**page down**' to move one _jump_length_.

* '**home**' or '**end**' to jump to the corresponding end.


***


# Examples

The modules [`examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/examples) and [`stand_alone_examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/stand_alone_examples) include an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

## Template

The following examples focus on the creation of the `DatePicker`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_datepicker import *
    import urwid

    PALETTE = [("reveal_focus",             "black",            "white"),
               ("dp_barActive_focus",       "light gray",       ""),
               ("dp_barActive_off_focus",   "black",            ""),
               ("dp_barInactive_focus",     "dark gray",        ""),
               ("dp_barInactive_off_focus", "black",            ""),
               ("dp_placeholder_focus",     "",                 ""),
               ("dp_placeholder_off_focus", "",                 ""),
               ("dp_highlight_focus",       "black",            "brown",   "standout"),
               ("dp_highlight_off_focus",   "white",            "black")]


    class TestApp():
        def __init__(self):
            datepicker = # insert example here
            
            main_widget = urwid.Filler(datepicker, "top")
            
            self.loop = urwid.MainLoop(main_widget,
                                       PALETTE)

        def start(self):
            self.loop.run()


    # run TestApp
    TestApp().start()

To quit the test program, use 'ctrl + c'.

## Minimal
    
    DatePicker(2018, 10, 23,                             # Initial date: 23 October 2018
               highlight=("reveal_focus", None))         # By default, the focused picker is not highlighted.
![Demonstration of example 'Minimal'](https://i.imgur.com/ngppRFF.png)

## Limited range

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               date_range=DatePicker.Range.ONLY_FUTURE)  # Limits the date pool to future dates.
![Demonstration of example 'Limited Range'](https://i.imgur.com/91lDpuR.png)

## No KeyModifier

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               key_modifier=KeyModifier.NONE)

## Numerical months

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               month_names=[str(i) for i in range(13)])  # pass a list with strings
![Demonstration of example 'Numerical months'](https://i.imgur.com/lra1j36.png)

## Two digit day

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               day_format=[DatePicker.DayFormat.DAY_OF_MONTH_TWO_DIGIT])
![Demonstration of example 'Two digit day'](https://i.imgur.com/sIooSQ9.png)

## Arrange the pickers differently

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               arrangement=DatePicker.Arrangement.YEAR_MONTH_DAY)
![Demonstration of example 'Arrange the pickers differently'](https://i.imgur.com/vjFWfAF.png)

## ISO-8601

    DatePicker(2018, 10, 23,                          
               highlight=("reveal_focus", None),
               month_names=[str(i).zfill(2) for i in range(13)],
               day_format=[DatePicker.DayFormat.DAY_OF_MONTH_TWO_DIGIT],
               arrangement=DatePicker.Arrangement.YEAR_MONTH_DAY)
![Demonstration of example 'ISO-8601'](https://i.imgur.com/xdRZFIL.png)

## Stylish

    DatePicker(2018, 10, 23,
               top_covered=("ᐃ",  "dp_barActive_focus", "dp_barActive_off_focus"),
               top_exposed=("───", "dp_barInactive_focus", "dp_barInactive_off_focus"),
               bottom_covered=("ᐁ",  "dp_barActive_focus", "dp_barActive_off_focus"), 
               bottom_exposed=("───", "dp_barInactive_focus", "dp_barInactive_off_focus"), 
               highlight=("dp_highlight_focus", "dp_highlight_off_focus"))
![Demonstration of example "stylish"](https://i.imgur.com/nafB32m.png)

## Compact

    DatePicker(2018, 10, 23,
               highlight=("reveal_focus", None),
               month_names=[str(i) for i in range(13)],
               day_format=[DatePicker.DayFormat.DAY_OF_MONTH_TWO_DIGIT],
               min_width_each_picker=4,
               width_day_picker=[4],
               width_month_picker=[4],
               width_year_picker=[6],
               space_between=1)
![Demonstration of example 'compact'](https://i.imgur.com/w26PwTJ.png)

## Other ratio

    DatePicker(2018, 10, 23,
               highlight=("reveal_focus", None),
               day_format=[DatePicker.DayFormat.DAY_OF_MONTH_TWO_DIGIT],
               min_width_each_picker=4,
               width_day_picker=["weight", 1],
               width_month_picker=["weight", 2],
               width_year_picker=["weight", 2])
![Demonstration of example 'Other ratio'](https://i.imgur.com/geZj6UL.png)

## ISO-8601 + Styled + Compact

    DatePicker(2018, 10, 23,
               month_names=[str(i).zfill(2) for i in range(13)],
               day_format=[DatePicker.DayFormat.DAY_OF_MONTH_TWO_DIGIT],
               arrangement=DatePicker.Arrangement.YEAR_MONTH_DAY,
               min_width_each_picker=4,
               width_day_picker=(4,),
               width_month_picker=(4,),
               width_year_picker=(6,),
               space_between=1,
               top_covered=("ᐃ",  "dp_barActive_focus", "dp_barActive_off_focus"),
               top_exposed=("───", "dp_barInactive_focus", "dp_barInactive_off_focus"),
               bottom_covered=("ᐁ",  "dp_barActive_focus", "dp_barActive_off_focus"), 
               bottom_exposed=("───", "dp_barInactive_focus", "dp_barInactive_off_focus"), 
               highlight=("dp_highlight_focus", "dp_highlight_off_focus"))
![Demonstration of example 'ISO-8601 + Styled'](https://i.imgur.com/nVyj0Lp.png)


***


# Implementation

## Design decisions

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a `KeyModifier` can be passed. If so the widget will only  respond to the key stroke if the appropriate modifier is additionally pressed. ('up' -> 'ctrl up'.)

* The presentation of months and weekdays can be changed by passing alternative values (e.g. abbreviations or numerical representations).

* Since there are different needs regarding the appearance of the day picker, an iterable can be passed to `day_format`, which allows a customization of the presentation.

* Because each year usually has the same number of months, there is a list of month values, which is more or less always used.  
The exception is when the date range is limited, because then the first or last year may have a shortened month list. This shortened list is generated at the beginning and used in the appropriate cases.

* Since only a relatively small section of the year range (1 - 9999) is likely to be used, the year picker is implemented as an `IntegerPicker` and generates the values only when they are needed.

* Day picker and month picker are actually `IndicativeListBox` widgets. To mimic a selection widget, they are wrapped in a [urwid.BoxAdapter](http://urwid.org/reference/widget.html#urwid.BoxAdapter) with size 3. Since two rows are used for the bars, this size makes exactly one list item visible.