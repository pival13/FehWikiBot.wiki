[A module](https://github.com/pival13/FehWikiBot/blob/master/map.py) which will solely call other modules in order to create or edit pages, or display informations on the terminal.

## Functions

### parseMapId()
&emsp;**`parseMapId(mapId)`**

| Parameters | Type   |
|------------|--------|
| mapId      | String |

----

### parseTagUpdate()
&emsp;**`parseTagUpdate(tag)`**

| Parameters | Type   |
|------------|--------|
| tag        | String |

----

### findEvents()
&emsp;**`findEvents(tag)`**

| Parameters | Type   |
|------------|--------|
| tag        | String |

----

### findUpcoming()
&emsp;**`findUpcoming()`**

----

### main()
&emsp;**`main(arg)`**

| Parameters | Type          |
|------------|---------------|
| arg        | List (String) |

----


## \_\_main\_\_

```bash
python3 map.py "upcoming"
python3 map.py tag_update
python3 map.py mapId [...]
```