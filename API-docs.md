- GET: `/api/todo` Lists the todo lists
```
{
  'lists': [
    {
      'id': 0,
      'name': 'List #1',
      'items': [
        {
          'id': 0,
          'name': 'Item #1', 
          'priority': 'LOW',
          'done': false
        }
      ]
    }
  ]
}
```
- POST: `/api/new/list?name=$NAME` Creates a new list with the specified name
```
{
  'id': 0
}
```
- POST: `/api/new/item?listid=$LISTID&name=$NAME&priority=$PRIORITY` Adds a new item with the specified name and the specified priority to the specified list
```
{
  'id': 0
}
```
- POST: `/api/new/item?listid=$LISTID&name=$NAME` Also adds a new item with the specified name and puts priority to 'LOW'
```
{
  'id': 0
}
```
- DELETE: `/api/delete/list?id=$ID` Deletes the specified list
- DELETE: `/api/delete/item?id=$ID` Deletes the specified item from the specified list
- PUT: `/api/rename/list?id=$ID&name=$NAME` Renames the specified list to the specified name
- PUT: `/api/rename/item?id=$ID&name=$NAME` Renames the specified item of the specified list to the specified name
- PUT: `/api/priority?id=$ID&priority=$PRIORITY` Changes the priority of the specified item of the specified list to the specified priority
- PUT: `/api/mark?id=$ID` Marks/Unmarks the specified item of the specified list as done