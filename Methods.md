### `table.count(tbl)`
Returns the total number of the element in a table.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: number

Example:
```lua
table.count({'bunch', 'of', 'string'}) --> 3
```

### `table.deepcount(tbl)`
Returns the total number of the element in a table recursively.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: number

Example:
```lua
table.count({'bunch', 'of', 'string', {'and', 'even', 'more', 'string'}}) --> 7
```

### `table.includes(tbl, value)`
Determines whether the table contains a value, returning `true` or `false` as appropriate.
Parameters:
parameter | type
----------|-----
tbl       | table
value     | table

Returns: boolean

Example:
```lua
table.includes({'Bob', 'Jeff', 'Andrew'}, 'Andrew') --> true
```