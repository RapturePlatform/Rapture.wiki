# Table API

For manipulating Rapture tables. Tables are data warehouses in Rapture that are used primarily internally to manage things such as indexes on other data. The terms index and table are used interchangeably in Rapture.

<aside class="warning">
This api is deprecated: "The Table api is deprecated, use the index api instead"
</aside>
## createTable

```java
HttpTableApi tableApi = new HttpTableApi(loginApi);
RaptureTableConfig retVal = tableApi.createTable(indexURI, config);
```

```python
retVal = baseAPI.doTable_CreateTable(indexURI, config);
```

<aside class="warning">
This function is deprecated: "The Table api is deprecated, use the index api instead"
</aside>

**Entitlement**: `/admin/index`

Creates a RaptureTableConfig object with the specified configuration and stores it
in the config repo.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
indexURI | String | 
config | String | 


### Return value

Type | Description
---- | -----------
RaptureTableConfig | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureTableConfig
*Holds the config info for a Rapture table, as described in the table API.*

Field | Type
----- | ----
name | String
config | String
authority | String

## getTablesForAuthority

```java
HttpTableApi tableApi = new HttpTableApi(loginApi);
List<RaptureTableConfig> retVal = tableApi.getTablesForAuthority(authority);
```

```python
retVal = baseAPI.doTable_GetTablesForAuthority(authority);
```

<aside class="warning">
This function is deprecated: "The Table api is deprecated, use the index api instead"
</aside>

**Entitlement**: `/admin/index`

Gets the configs for all tables in a given authority.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
authority | String | 


### Return value

Type | Description
---- | -----------
List<RaptureTableConfig> |

## getTable

```java
HttpTableApi tableApi = new HttpTableApi(loginApi);
RaptureTableConfig retVal = tableApi.getTable(indexURI);
```

```python
retVal = baseAPI.doTable_GetTable(indexURI);
```

<aside class="warning">
This function is deprecated: "The Table api is deprecated, use the index api instead"
</aside>

**Entitlement**: `/admin/index`

Gets the config for a specified table.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
indexURI | String | 


### Return value

Type | Description
---- | -----------
RaptureTableConfig | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureTableConfig
*Holds the config info for a Rapture table, as described in the table API.*

Field | Type
----- | ----
name | String
config | String
authority | String

## deleteTable

```java
HttpTableApi tableApi = new HttpTableApi(loginApi);
boolean retVal = tableApi.deleteTable(indexURI);
```

```python
retVal = baseAPI.doTable_DeleteTable(indexURI);
```

<aside class="warning">
This function is deprecated: "The Table api is deprecated, use the index api instead"
</aside>

**Entitlement**: `/admin/index`

Deletes a RaptureTableConfig from the config repo.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
indexURI | String | 


### Return value

Type | Description
---- | -----------
boolean |

## queryTable

```java
HttpTableApi tableApi = new HttpTableApi(loginApi);
List<TableRecord> retVal = tableApi.queryTable(indexURI, query);
```

```python
retVal = baseAPI.doTable_QueryTable(indexURI, query);
```

<aside class="warning">
This function is deprecated: "The Table api is deprecated, use the index api instead"
</aside>

**Entitlement**: `/admin/index`

Runs a TableQuery on a given table/index URI.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
indexURI | String | 
query | TableQuery | 


### Return value

Type | Description
---- | -----------
List<TableRecord> | 


<aside class="notice">
Types used in this function
</aside>


#### TableQuery
*Describes a query made against a table.*

Field | Type
----- | ----
fieldTests | List(TableSelect)
fieldReturns | List(String)
sortFields | List(TableColumnSort)
skip | int
limit | int