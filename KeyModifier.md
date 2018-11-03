Represents key modifiers such as `ctrl` or `shift`. 
 
Not every combination of modifier and key is useful.


***


## Values:

* **_`NONE`_** represents **no modifier**  
* **_`SHIFT`_** represents **shift**  
* **_`META`_** represents **alt**  
* **_`CTRL`_** represents **control**  
* **_`SHIFT_META`_** represents **shift + alt**   
* **_`SHIFT_CTRL`_** represents **shift + control**  
* **_`META_CTRL`_** represents **alt + control**  
* **_`SHIFT_META_CTRL`_** represents **shift + alt + control**  


## Methods
* **`prepend_to(key, separator=" ")`** -> _str_  
Adds the respective modifier in front of `key` and returns the result.
  * **`key`**: _str_  
  * **`separator`**: _str_  