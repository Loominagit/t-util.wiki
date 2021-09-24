## Notes
Keep in mind that this wiki is W.I.P. (Work In Progress), meaning not all additional methods documented in this page at the moment.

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

### `table.deepCount`
Returns the total number of the element in a table recursively.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: number

Example:
```lua
table.deepCount({'bunch', 'of', 'string', {'and', 'even', 'more', 'string'}}) --> 7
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

### `table.copy`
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

### `table.deepCopy`
Returns a copy of table, recursively. If a table is encountered, it is recursively deep-copied. Metatables are not copied.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: table

Example:
```lua
local data = {
    Cash = 69,
    Gems = 420,
    Inventory = {
        'very cool item #1',
        'very cool item #2'
    }
}
local duplicate = table.deepCopy(data)
duplicate.Cash = 100
duplicate.Gems = 500
table.insert(data.Inventory, 'epic item')

print(data) --> { Cash = 69, Gems = 420, Inventory = { 'very cool item #1', 'very cool item #1' } }
print(duplicate) --> { Cash = 100, Gems = 500, Inventory = { 'very cool item #1', 'very cool item #1', 'epic item' } }
```

### `table.reverse`
Reverses the element of an array-like table in place.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: nil

Example: ```lua
local array = {1, 2, 3, 4, 5}
table.reverse(array)
print(array) --> {5, 4, 3, 2, 1}
```

### `table.reversed`
Returns a copy of an array-like table with its element in reverse order. The original remains unchanged.

Parameters:
parameter | type
----------|-----
tbl       | table

Returns: nil

Example: ```lua
local array = {1, 2, 3, 4, 5}
local duplicate = table.reversed(array)
print(array, duplicate) --> {1, 2, 3, 4, 5} {5, 4, 3, 2, 1}
```