1. Goto menu Setup>Business Processes configuration<br/>
You will see the list of usual fields that have been migrated to this flexible field definition (here, sorted by field group, row and horizontal alignment) : 
![Screenshot1](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-Screenshot1.png)
2. Click on "Add" or select one existing field to modify it : 
![Screenshot2](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-Screenshot2.png)<br/>
The fields with a red border are controlled.
3. Fill in a field "**name**"<br/>
The field "name" is mandatory, must be lowercase, start with a letter, followed by letters, digits or underscores.<br/>
Some words are reserved and may not be used : id, name, completename, is_deleted, entities_id, is_recursive, sons_cache, ancestors_cache, date_mod.<br/>
Depending on the "Search Data Type", the name must match some rules : 
* if it is a "dropdown" list, it must end with "s_id"
  moreover, if it's your own dropdown list, it must also start with "plugin_dataflows_", being followed by a plural name (without other underscore) ending thus with "s_id". The plural name corresponds to the singular name used in §12.3.1, 2nd bullet.
* otherwise, it may not end with "s_id"
4. Fill in a field "**description**"<br/>
The field is mandatory.<br/>
This will appear as field label, on the "Business Process" detail form.
5. Fill in a "**field group**", a "**row**" and an "**horizontal alignment**"<br/>
"Row" and "Hor.alignment" are mandatory.<br/>
5.1 "**Field group**" may be empty : in this case, the field (name) will always be displayed, otherwise it will be displayed in an "accordion" that can be expanded or not.<br/>
The combination "Field group"+"Row"+"Hor.alignment" must be unique.<br/>
4 groups are predefined : "A_main", "B_detail", "C_operation" and "D_contact". <br/>
![Screenshot3](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-Screenshot3.png)<br/>
You can add a new group (directly, by clicking the "+" sign, beside the field), modify one or suppress one, via the menu Dropdowns>Apps structures>Field groups.<br/>
![Screenshot6](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-Screenshot6.png)<br/>
5.1.1 Fill in the "_Name_" (it is mandatory).<br/>
5.1.2 Fill in the "_Comments_" (it is mandatory).<br/>
This will be displayed as the accordion's description.<br/>
5.1.3 Fill in the "_Sort order_" (it is mandatory).<br/>
This will determine the accordions display sequence. The number must be unique.<br/>
5.1.4 Fill in the "_Is visible on opening_".<br/>
This will determine whether the accordion is expanded or not, on form opening.<br/>
If you suppress a field group, you are advised to suppress first the fields of this group. Otherwise, these fields will not be displayed anymore but they will stay in the database schema.<br/>
5.2 "**Row**" identifies the row in the (maybe empty) group.<br/>
5.3 "**Hor.alignment**" specifies the column location and space used among the 3 columns in the row (left, center or right).<br>
A field can use 
* 1 (left, center, right or straddling 2 columns), 
* 2 (left+center, center+right), or 
* 3 (full row)<br/>
columns :<br/>
![Screenshot4](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-screenshot4.png)<br/>
6. Fill in the "**DB Field Type**".<br/>
It is mandatory.<br/>
* if it is a "dropdown" list, you must choose "INT UNSIGNED".
* otherwise, choose the type corresponding to your usage.
7. Fill in the "**Search Data Type**".<br/>
It is mandatory and you should not add values to this table (although there is a "+" sign).<br/>
You must choose among : 
* bool : the field is a boolean displayed as a dropdown list with the values "Yes" or "No". The "DB Field Type" should be "TINYINT UNSIGNED".<br/>
* date : the field is a date, chosen in a calendar.<br/>
* datetime : the field is a timestamp.<br/>
* dropdown : the available values will be displayed in a list. The "DB Field Type" must be "INT UNSIGNED".<br/>
* itemlink : the field will be "clickable" to this item
* number : the "DB Field Type" must be one of "INT", "SMALLINT", "TINYINT", "INT UNSIGNED", "SMALLINT UNSIGNED", "TINYINT UNSIGNED".<br/>
* text : the field is displayed on 1 line and the "DB Field Type" must be "varchar(255)".<br/>
* textarea : the field is displayed on several lines and the "DB Field Type" must be chosen among "TEXT" or "MEDIUMTEXT".<br/>
See GLPI's [Search Engine - data types](https://glpi-developer-documentation.readthedocs.io/en/master/devapi/search.html#data-types) documentation for more details.<br/>
8. Change the field "**Is read-only ?**" from its default value "No" to "Yes", if needed.<br/>
9. Change the field "**Search disabled**" from its default value "Yes" to "No", if needed.<br/>
If the value is "Yes", the field cannot be used in the search criteria and it can only be selected for display in the list form.<br/>
10. Change the field "**Massive action allowed**" from its default value "No" to "Yes", if needed.<br/>
11. Choose the "**Is linked to another class ?**" field value.<br/>
For a dropdown or treedropdown list, this must be "Yes".<br/>
12. "**Linked class**" must be filled, if "Is linked to another class ?" is "Yes".<br/>
12.1 You can choose among the list of GLPI's core assets or <br/>
12.2 you can add other asset lists or <br/>
12.3 you create your own dropdown list.<br/>
In the last 2 cases, you click on the "+" sign, beside the field.<br/>
![Screenshot5](https://github.com/ericferon/glpi-dataflows/blob/3eb503dd52644d13c38ac1a964082ab26e38c2db/DataflowsConfig-screenshot5.png)<br/>
12.3.1 You fill in the "_Name_" field with : <br/>
* either an existing class name
* either your own class name, in CamelCase, that must start with "PluginDataflows" and be followed by a singular word, whose plural form is used in §3, 1st bullet.<br/>
12.3.2 You change "_Has own dropdown_" to "Yes", in the rare cases where the "other asset list" has its own (non-standard) dropdown display function.<br/>
12.3.3 You change "_Is limited by entity_" to "Yes", if the values are entity-dependent.<br/>
12.3.4 You change "_Is hierarchical dropdown_" to "Yes", if the values are organized in a parent-child relation.<br/>
12.3.5 You fill in the field "_As view on table_" with the name of a table ("glpi_...") if this table is already used in another class<br/>
12.3.6 You can specify a WHERE clause for the view (without the reserved word WHERE), in the field "_View limited by WHERE clause_".

13. **Join parameters** <br/>
See GLPI's [Search Engine - Join parameters](https://glpi-developer-documentation.readthedocs.io/en/master/devapi/search.html#join-parameters) documentation for more details.<br/>
An array (with []) is expected as one character string, like in the GLPI's documentation example.<br/>
14. Click on "Add" or "Save" button