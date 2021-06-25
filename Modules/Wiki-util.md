[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/wikiUtil.py) holding several useful functions which mainly perform API requests.

[[_TOC_]]

## Functions

### waitSec()
&emsp;**`waitSec(time)`**

| Parameter | Type    |
|-----------|---------|
| time      | Integer |

**Return:** —

----

### getPages()
&emsp;**`getPages(nameLike)`**

| Parameter | Type   |
|-----------|--------|
| nameLike  | String |

**Return:** List (String)

----

### getPagesWith()
&emsp;**`getPagesWith(content)`**

| Parameter | Type   |
|-----------|--------|
| content   | String |

**Return:** List (String)

----

### getPageContent()
&emsp;**`getPageContent(pages)`**

| Parameter | Type                    |
|-----------|-------------------------|
| pages     | List (String) OR String |

**Return:** Dict (String, String)

----

### getPageRevision()
&emsp;**`getPageRevision(page, revision)`**

| Parameter | Type    |
|-----------|---------|
| page      | String  |
| revision  | Integer |

**Return:** String

----

### _exportPage()
&emsp;**`_exportPage(name, content, summary, minor, create, attempt)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| name      | String  |         |
| content   | String  |         |
| summary   | String  | None    |
| minor     | Boolean | False   |
| create    | Boolean | False   |
| attempst  | Integer | 0       |

**Return:** [API's Edit response](https://www.mediawiki.org/wiki/API:Edit)

----

### exportPage()
&emsp;**`exportPage(name, content, summary, minor, create)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| name      | String  |         |
| content   | String  |         |
| summary   | String  | None    |
| minor     | Boolean | False   |
| create    | Boolean | False   |

**Return:** —

----

### exportSeveralPages()
&emsp;**`exportSeveralPages(group, summary, minor, create)`**

| Parameter | Type                  | Default |
|-----------|-----------------------|---------|
| group     | Dict (String, String) |         |
| summary   | String                | None    |
| minor     | Boolean               | False   |
| create    | Boolean               | False   |

**Return:** —

----

### deleteToRedirect()
&emsp;**`deleteToRedirect(pageToDelete, redirectionTarget)`**

| Parameter         | Type   |
|-------------------|--------|
| pageToDelete      | String |
| redirectionTarget | String |

**Return:** ([API's Delete response](https://www.mediawiki.org/wiki/API:Delete), [API's Edit response](https://www.mediawiki.org/wiki/API:Edit))

----

## Internal globals

### now

**Type:** [Datetime](https://docs.python.org/3/library/datetime.html#datetime-objects) object