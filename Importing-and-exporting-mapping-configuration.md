Sometimes you have to import the same mapping (file columns to database columns) for more than one file. Germinate Daim supports this by keeping the mapping as long as the newly loaded input file contains the same columns as the ones that are already mapped.

But what do you do if you want to close Germinate Daim between sessions and still be able to re-use a previous mapping? We now offer the option to export the mapping configuration to an `.xml` file. This file can then be restored the next time you want to import data with this mapping.

[[images/daim-import-export.png]]

Under `File` `>` `Import/Export`, you will find two options. The first will allow you to import an `.xml` file with a Germinate Daim mapping to restore it while the second option will export the current mapping to an `.xml` file.

# File format

If you want to create your own file, this is the format it has to be in:

	<g3di>
	 <input-file>D:\locations.txt</input-file>
	 <target-table>locations</target-table>
	 
	 <simple-mapping>
	   <file-column>AccentCity</file-column>
	   <database-column>site_name</database-column>
	 </simple-mapping>
	 <simple-mapping>
	   <file-column>Latitude</file-column>
	   <database-column>latitude</database-column>
	 </simple-mapping>
	 <simple-mapping>
	   <file-column>Longitude</file-column>
	   <database-column>longitude</database-column>
	 </simple-mapping>

	 <reference-mapping>
	   <file-column>Country</file-column>
	   <database-column>country_id</database-column>
	   <reference-table>countries</reference-table>
	   <reference-column>country_code2</reference-column>
	 </reference-mapping>

	 <constant-mapping>
	   <constant>1</constant>
	   <database-column>locationtype_id</database-column>
	 </constant-mapping>

	 <date-mapping>
	   <file-column>created_on</file-column>
	   <database-column>created_on</database-column>
	   <date-format>yyyy-MM-dd</date-format>
	 </date-mapping>
	 <date-mapping>
	   <database-column>created_on</database-column>
	   <date>2015-01-01</date>
	 </date-mapping>
	 <date-mapping>
	   <database-column>created_on</database-column>
	   <now>true</now>
	 </date-mapping>
	</g3di>

We'll now explain how to read this file:

 - `input-file`: The file containing your data.
 - `target-table`: The Germinate database table you want to import data into.
 - `simple-mapping`: A simple mapping is a direct mapping between a column from the input file and a column in the database.
   - `file-column`: The column header in the input file.
   - `database-column`: The database column name.
 - `reference-mapping`: Similar to the simple mapping, but this time you can define a Key Lookup.
   - `file-column`: The column header in the input file.
   - `database-column`: The database column name.
   - `reference-table`: The Germinate table containing the item you wish to reference.
   - `reference-column`: The column containing the value of the item you wish to reference.
 - `constant-mapping`: This will map a constant value to a specific database column for all items. This can be useful for constants or foreign keys (if you know the id).
   - `database-column`: The database column name.
   - `constant`: The constant value.
 - `date-mapping`: A date mapping can be of three forms (ref. Date Options). A constant date, the current timestamp or a way of defining the format your date from the input file is in.
   - `database-column`: The database column name.
   - `file-column`: The column header in the input file (only used in combination with `date-format`).
   - `date-format`*: This is the custom format that will be used to parse the date from the input file.
   - `date`*: The constant date to use.
   - `now`*: Set to `true` to use the current timestamp.

In the case of the `date-mapping`, make sure to only use one of the elements marked with a star (`*`).

# Example

Once the mapping is loaded it will look something like this:

[[images/daim-import-export-example.png]]

Note that we only included one of the `date-mappings` as more than one mapping to the same database column is not valid.