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
- DELETE: `/api/delete/list?listid=$LISTID` Deletes the specified list
- DELETE: `/api/delete/item?itemid=$ITEMID` Deletes the specified item from the specified list
- PUT: `/api/rename/list?listid=$LISTID&name=$NAME` Renames the specified list to the specified name
- PUT: `/api/rename/item?itemid=$ITEMID&name=$NAME` Renames the specified item of the specified list to the specified name
- PUT: `/api/priority?itemid=$ITEMID&priority=$PRIORITY` Changes the priority of the specified item of the specified list to the specified priority
- PUT: `/api/mark?itemid=$ITEMID` Marks/Unmarks the specified item of the specified list as done