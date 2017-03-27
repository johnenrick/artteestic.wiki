# Components
Components are _vue-components_ that acts as a plug in that can be used in different modules

## Common Module
Common Module Component is a component that commonly used in different modules. It component groups the **Table Component** and **Form Component**. It handles the communication between this two components.
### How to use
Common Module has accepts five configuration objects:  
* **form_setting** see [Form Setting](https://github.com/johnenrickplenos/artteestic/wiki/Components#form_setting)
* **form_input_setting** [Form Input Setting](https://github.com/johnenrickplenos/artteestic/wiki/Components#form_input_setting)
* **column_setting** see [Table Component](https://github.com/johnenrickplenos/artteestic/wiki/Components#column_setting)
* **api** the api controller in underscore case
* **filter_setting**_(optional)_ see [Filter Setting](https://github.com/johnenrickplenos/artteestic/wiki/Components#filter_setting)

##Table
A component used to display data from api in table form. It has the following behavior:  
* List data from API
* Filter data
* Modify row

### Props
### FILTER_SETTING
_Array_  
Contains the settings for the filter  
_snippet:_ tblfltr
```
filterSetting : [{
    name : , //name of the filter, this is also the name of the database column if db_name is not specified
    [options],
}]
```

### COLUMN_SETTING
_Array_  
Contains of columns and its settings in the table  
_snippet:_ tblcol
```
columnSetting : [
  {
    name : "Code"
  },
]
```
|Key|Required|Default|Type|Description|
|---|---|---|---|---|
|name|Yes| |String|The name of the column. It is also the db_name if db_name is not specified|
|db_name|No| underscore(name)|String| The column name in database. Use "." to indicate table. e.g. table_name.column_name|
|type|No|Text|String|The field type of the table row data. See [Field Types](https://github.com/johnenrickplenos/artteestic/wiki/Field-Types)|
|rowspan|No|2|Int| The rowspan of a table header. If this header has a subheader, use the value 1.|
|colspan|No|1|Int| The colspan of a table header. If the header has a subheader, use a value that correspond to the number of it subheader.|
|value_function|No| |Function| This function is called if the column value is calculated. It accepts an object which contains the value of the whole **_row_**. The function must return the calculated value|
|sub| | | Column Setting Object| Contain column object list for sub column|
## Form Configuration
Form configuration has two parts: Form setting, and formInputSetting

### FORM_SETTING
It contains information about the form. So far, it is only used for the title
```javascript
formSetting :{
    title : "Product Detail"
},
```
### FORM_INPUT_SETTING
It is an object which contains the settings of each field in the form. The key of each object is the db_name. A setting doesn't need to have an option but need to have an object. e.g. _db_name = {}_
```
db_name = {[options]}
```

|Key|Default|Type|Description|
|---|---|---|---|
|label|word(db_name)|String|The label of the field|
|placeholder|label|String|The placeholder of the field|
|type|text|String|The type of the field. see [Form Field Types](https://github.com/johnenrickplenos/artteestic/wiki/Common-Module-Component#field-types)|
|default_value|null or ""|Any|The default value of the field|
|col|12|Int|The column width base on bootstrap grid system|
|col_label|6 or 3|Int|The column width of the label base on bootstrap form group. if col is 6 the default is 6 else default is 3|
|select_option|0|Object| **_Required_** if field type is _select_. [Form Field Types](https://github.com/johnenrickplenos/artteestic/wiki/Common-Module-Component#field-types)|
|value_changed| |Function| A function called after the field value has changed. It accepts the form values and component instance. Used to modify form value and settings depending on the input|
|form_group_\<group_name\>| |Object| Create a group of form input setting. Use to group or nest fields. See [Form Field Types](https://github.com/johnenrickplenos/artteestic/wiki/Common-Module-Component#field-types)|

#### Field Types
By default, the types acts the same way as html input. But there are type that has its own behavior

|Type|Value Type|Options|Description|
|---|---|---|---|
|text|String| | See [Field Types](https://github.com/johnenrickplenos/artteestic/wiki/Field-Types#field-types) |
|number|Int/Float/Double| | See [Filter Types](https://github.com/johnenrickplenos/artteestic/wiki/Field-Types#field-types)|
|decimal|number| | See [Filter Types](https://github.com/johnenrickplenos/artteestic/wiki/Field-Types#field-types)|
|checkbox|tinyInt(1)| |A checkbox input|
|checkbox_option|tinyInt(1)|A checkbox in which the label is on the rightside of the checkbox input|
|select|Int| select_option| A select input. Its options should be configured thought select_option|
| | | options| A list of objects that will be use as option in select. The object has two properties: value and text. e.g. `[{value:1, text:Activity}]`|
| | | option_function| A **Function** used two generate the _options_. This function is called everytime the form refreshes. It accepts to arguments: _formInputSetting_ for modifying the form input and the component instance|

#### Form Group
Form group is used to group inputs. It accepts most of input setting's options such as `col`. Options are all optional except for **inputSetting**

|Key|Default|Type|Description|
|---|---|---|---|
|col|12|Int|The column width base on bootstrap grid system|
|border_style|None| String|Add a border to the form group. It can be `"all"`, `"x"`(top & bottom), `"y"`(left & right)|
|group_name| | String| The group label that appears in the top border|
|background| |String| The background color of the form group which include its container|
|input_setting| | Object|**Required**. See [Form Input Setting](https://github.com/johnenrickplenos/artteestic/wiki/Common-Module-Component#form-input-setting)|


