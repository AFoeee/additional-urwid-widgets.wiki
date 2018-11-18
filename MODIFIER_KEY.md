Represents modifier keys such as **ctrl**, **shift** and so on. 
 
Not every combination of modifier and key is useful.


***


### Contents

1. [Implementation](#implementation)
   1. [Enum values](#enum-values)
   2. [Methods](#methods)


***


# Implementation

## Enum values:

* **_`NONE`_** represents **no modifier**  
* **_`SHIFT`_** represents **shift**  
* **_`ALT`_** represents **alt**  
* **_`CTRL`_** represents **control**  
* **_`SHIFT_ALT`_** represents **shift + alt**   
* **_`SHIFT_CTRL`_** represents **shift + control**  
* **_`ALT_CTRL`_** represents **alt + control**  
* **_`SHIFT_ALT_CTRL`_** represents **shift + alt + control**  


## Methods
* **`append_to(text, separator=" ")`** -> _str_  
Adds the respective modifier behind the `text` and returns the result.
  * **`text`**: _str_  
  * **`separator`**: _str_  

* **`prepend_to(text, separator=" ")`** -> _str_  
Adds the respective modifier in front of `text` and returns the result.
  * **`text`**: _str_  
  * **`separator`**: _str_  