### `table.count`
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

### `table.deepcount`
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

### `table.includes`
Determines whether the table contains the passed `value`, returning `true` or `false` as appropriate.

Parameters:
parameter | type
----------|-----
tbl       | table
value     | any

Returns: boolean

Example:
```lua
table.includes({'Bob', 'Jeff', 'Andrew'}, 'Andrew') --> true
```

### `table.has`
Determines if the table has `index` on it, returning `true` or `false` as appropriate.

Parameters:
parameter | type
----------|-----
tbl       | table
index     | any

Returns: boolean

Example:
```lua
local t = {
    data = {
        value = 0,
        info = 'cool'
    },
    users = {
        '878973176219', '7287643892364'
    }
}
table.has(t, 'data') --> true
```

### `table.isEmpty`
Determines if the table is not empty. Returns `true` or `false`, as appropriate.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: boolean

Example:
```lua
table.isEmpty({}) --> true
table.isEmpty({2, 3, 0, 1}) --> false
```

### `table.isArray`
Determines if the table is a array-like table.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: boolean

Example:
```lua
table.isArray({1, 2, 3}) --> true
table.isArray({something = 'Rick'}) --> false
```

### `table.isDictionary`
Determines if the table is a dictionary-like table.
A dictionary is defined as a table containing keys that are not positive integers. (e.g. `{ [19] = 'random text', debug = true }`)

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: boolean

Example:
```lua
table.isDictionary({1, 9, 8, 7}) --> false
table.isDictionary({something = 'Astley'}) --> true
```

## `table.copy`
Returns a new copy of the table, one layer deep.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: table

Example:
```lua
local original = {'Itadori Yuuji', 'Nobara Kugisaki'}
local duplicate = table.copy(original)
table.insert(duplicate, 'Ryomen Sukuna')
print(original, duplicate) --> {'Itadori Yuuji', 'Nobara Kugisaki'} {'Itadori Yuuji', 'Nobara Kugisaki', 'Ryomen Sukuna'}
```