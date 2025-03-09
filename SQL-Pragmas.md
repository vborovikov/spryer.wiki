# Pragma Organization in SQL Files

This document outlines the rules and conventions for organizing pragmas within SQL files that are intended to be parsed and loaded by the `DbScriptMap` class. Pragmas are special directives used to provide metadata and instructions for how the SQL scripts should be interpreted.

## 1. Pragma Marker:

- All pragmas must begin with the `"--@"` marker. This marker signifies the start of a pragma directive.
- The pragma marker must be at the beginning of the line.
- There must be new line character before the marker

## 2. Pragma Format:

After the `"--@"` marker, the pragma follows the format:
```plaintext 
--@<pragma_name> <pragma_meta>
<pragma_data>
```
  * `<pragma_name>`: This is the name of the pragma (e.g., `script`, `version`, `execute`, `query`). It indicates the type of directive.
  * `<pragma_meta>`: This is optional metadata associated with the pragma. Its structure depends on the specific pragma. It can be empty. it could contain the name of the script, and/or list of parameters.
  * `<pragma_data>`: This is the actual body of the script when pragma name is `script`, or content of `version` pragma.

## 3. Pragma Examples:

### Script Pragma (Defining a Script):

```sql 
--@script MyStoredProc (@id int, @name varchar(255))
CREATE PROCEDURE MyStoredProc
	@id int,
	@name varchar(255)
AS
BEGIN
	SELECT * FROM MyTable WHERE id = @id AND Name = @name;
END;
```
  * `script`: The pragma name indicating a script definition.
  * `MyStoredProc`: The name of the SQL script.
  * `"(@id int, @name varchar(255))"`: The metadata specifying parameter definitions.
  * `CREATE PROCEDURE ... END;`: The SQL script text.

### Script pragma that does not require any parameters

```sql 
--@script MyQuery
SELECT * FROM MyTable;
```

### Version Pragma:

```sql 
--@version 1.2.3
```
  * `version`: The pragma name indicating the version of the script set.
  * `1.2.3`: The version number.

### Execute script

```sql 
--@execute MyExecute (@name varchar(255))
UPDATE MyTable
SET Name = @name
WHERE Id=1;
```
  * `execute`: Name of the pragma.
  * `MyExecute`: Name of the script.
  * `(@name varchar(255))`: Script parameter definition.
  * `UPDATE ...`: SQL script body.

### Query script

```sql 
--@query MyQuery (@id int)
SELECT *
FROM MyTable
WHERE id = @id;
```
  * `query`: Name of the pragma.
  * `MyQuery`: Name of the script.
  * `(@id int)`: Script parameter definition.
  * `SELECT ...`: SQL script body.

### Query-first script

```sql 
--@query-first MyQueryFirst ()
SELECT *
FROM MyTable
ORDER BY Id;
```
  * `query-first`: Name of the pragma.
  * `MyQueryFirst`: Name of the script.
  * `()`: No parameter are defined.
  * `SELECT ...`: SQL script body.

## 4. Multiple Pragmas:

- Multiple pragmas can exist within a single SQL file.
- Each pragma should be on a separate line, starting with the `"--@"` marker.
- Pragma data should be separated by the new line character.
- Any SQL code before the first pragma is ignored.

## 5. Script Name and Parameters:

**Script Name**: The script name (defined in the `<pragma_meta>` of a `script`, `execute`, or `query` pragma) must be enclosed in double quotes if it contains spaces or special characters, otherwise it could be left without double quotes.

**Parameters**: Parameters are declared as a list of comma separated values, each representing a parameter. Each parameter is declared as `@<name> <type>(<size>)` where `<size>` is optional.

**Parameters Definition**: parameter definition is optional, but if it defined, it should be inside round brackets `()`.

## 6. Script Body (Data):

- The SQL code associated with a script pragma is placed immediately after the `<pragma_data>` and is terminated by the next pragma marker or the end of the file.
- The SQL code can contain multiple statements.

## 7. Version Pragma:

- The `version` pragma is used to specify the version of the entire script file.
- The version number should be in the format `major.minor.patch.revision` (e.g., `1.0`, `1.2.3`, `2.5.1.0`).

## 8. Comments:

- Standard SQL comments (`--` for single-line comments, `/* ... */` for multi-line comments) can be used within the SQL code as usual.
- Multi-line comment must be closed with the `*/` to be valid.
- If the pragma marker is inside the multi-line comment, it is ignored.

## 9. Pragma Order:

- There is no strict requirement on the order of pragmas in the file, except that the first pragma is treated as the start of a file.
- If version pragma is declared after the first script, the version can be overwritten.

## 10. Valid pragma names:

`script`\
`version`\
`execute`\
`execute-reader`\
`execute-scalar`\
`query`\
`query-first`\
`query-first-default`\
`query-single`\
`query-single-default`\
`query-multiple`\
`query-unbuffered`

## 11. Custom pragmas

Any custom pragma that is not recognized as one of the valid names, will be added to the Pragmas dictionary, so it could be accessed by the script.

## 12. General Recommendations:

- Use clear and descriptive names for scripts.
- Keep the format of pragmas consistent throughout your SQL files.
- Use custom pragmas for any additional data.
- Use the version pragma to keep track of changes to your script files.

## Invalid examples:

```sql 
--@script My Stored Proc (@id int, @name varchar(255))
CREATE PROCEDURE MyStoredProc
	@id int,
	@name varchar(255)
AS
BEGIN
	SELECT * FROM MyTable WHERE id = @id AND Name = @name;
END;
```
* The name `My Stored Proc` should be inside double quotes.

```sql 
--@script "My Stored Proc" @id int, @name varchar(255)
CREATE PROCEDURE MyStoredProc
	@id int,
	@name varchar(255)
AS
BEGIN
	SELECT * FROM MyTable WHERE id = @id AND Name = @name;
END;
```
* Parameter definition should be inside round brackets.

```sql 
/*
--@script "My Stored Proc" (@id int, @name varchar(255))
*/
CREATE PROCEDURE MyStoredProc
	@id int,
	@name varchar(255)
AS
BEGIN
	SELECT * FROM MyTable WHERE id = @id AND Name = @name;
END;
```
* Pragma is ignored because it is inside the multiline comment.
