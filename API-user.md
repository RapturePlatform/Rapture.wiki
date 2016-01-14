# User API

The user API contains methods for users to query and manipulate their own accounts and sessions.
## getWhoAmI

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureUser retVal = userApi.getWhoAmI();
```

```python
retVal = baseAPI.doUser_GetWhoAmI();
```

**Entitlement**: `/everyone`

Returns account information for the current user.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
RaptureUser | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureUser
*Defines a user account for the Rapture system.*

Field | Type
----- | ----
username | String
userId | String
emailAddress | String
salt | String
hashPassword | String
description | String
inactive | Boolean
apiKey | Boolean
hasRoot | Boolean
passwordResetToken | String
tokenExpirationTime | Long

## logoutUser

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
void retVal = userApi.logoutUser();
```

```python
retVal = baseAPI.doUser_LogoutUser();
```

**Entitlement**: `/everyone`

Logs out the active user and terminates the current session.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
void |

## storePreference

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
void retVal = userApi.storePreference(category, name, content);
```

```python
retVal = baseAPI.doUser_StorePreference(category, name, content);
```

**Entitlement**: `/user/preferences`

Stores application preferences for the current user.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 
name | String | 
content | String | 


### Return value

Type | Description
---- | -----------
void |

## getPreference

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
String retVal = userApi.getPreference(category, name);
```

```python
retVal = baseAPI.doUser_GetPreference(category, name);
```

**Entitlement**: `/user/preferences`

Retrieves application preferences for the current user.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 
name | String | 


### Return value

Type | Description
---- | -----------
String |

## removePreference

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
void retVal = userApi.removePreference(category, name);
```

```python
retVal = baseAPI.doUser_RemovePreference(category, name);
```

**Entitlement**: `/user/preferences`

Removes a previously stored preference.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 
name | String | 


### Return value

Type | Description
---- | -----------
void |

## getPreferenceCategories

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
List<String> retVal = userApi.getPreferenceCategories();
```

```python
retVal = baseAPI.doUser_GetPreferenceCategories();
```

**Entitlement**: `/user/preferences`

This method will list the categories of preferences available for a user.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<String> |

## getPreferencesInCategory

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
List<String> retVal = userApi.getPreferencesInCategory(category);
```

```python
retVal = baseAPI.doUser_GetPreferencesInCategory(category);
```

**Entitlement**: `/user/preferences`

This method will list the preference documents in a category.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 


### Return value

Type | Description
---- | -----------
List<String> |

## updateMyDescription

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureUser retVal = userApi.updateMyDescription(description);
```

```python
retVal = baseAPI.doUser_UpdateMyDescription(description);
```

**Entitlement**: `/everyone`

Updates the description for the current user.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
description | String | 


### Return value

Type | Description
---- | -----------
RaptureUser | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureUser
*Defines a user account for the Rapture system.*

Field | Type
----- | ----
username | String
userId | String
emailAddress | String
salt | String
hashPassword | String
description | String
inactive | Boolean
apiKey | Boolean
hasRoot | Boolean
passwordResetToken | String
tokenExpirationTime | Long

## changeMyPassword

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureUser retVal = userApi.changeMyPassword(oldHashPassword, newHashPassword);
```

```python
retVal = baseAPI.doUser_ChangeMyPassword(oldHashPassword, newHashPassword);
```

**Entitlement**: `/everyone`

Changes the password for the current user.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
oldHashPassword | String | 
newHashPassword | String | 


### Return value

Type | Description
---- | -----------
RaptureUser | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureUser
*Defines a user account for the Rapture system.*

Field | Type
----- | ----
username | String
userId | String
emailAddress | String
salt | String
hashPassword | String
description | String
inactive | Boolean
apiKey | Boolean
hasRoot | Boolean
passwordResetToken | String
tokenExpirationTime | Long

## changeMyEmail

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureUser retVal = userApi.changeMyEmail(newAddress);
```

```python
retVal = baseAPI.doUser_ChangeMyEmail(newAddress);
```

**Entitlement**: `/everyone`

Changes the email for the current user.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
newAddress | String | 


### Return value

Type | Description
---- | -----------
RaptureUser | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureUser
*Defines a user account for the Rapture system.*

Field | Type
----- | ----
username | String
userId | String
emailAddress | String
salt | String
hashPassword | String
description | String
inactive | Boolean
apiKey | Boolean
hasRoot | Boolean
passwordResetToken | String
tokenExpirationTime | Long

## getServerApiVersion

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
ApiVersion retVal = userApi.getServerApiVersion();
```

```python
retVal = baseAPI.doUser_GetServerApiVersion();
```

**Entitlement**: `/everyone`

Retrieves the API version currently in use.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
ApiVersion | 


<aside class="notice">
Types used in this function
</aside>


#### ApiVersion
*The ApiVersion*

Field | Type
----- | ----
major | String
minor | String
micro | String

## runFilterCubeView

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureCubeResult retVal = userApi.runFilterCubeView(typeURI, scriptURI, filterParams, groupFields, columnFields);
```

```python
retVal = baseAPI.doUser_RunFilterCubeView(typeURI, scriptURI, filterParams, groupFields, columnFields);
```

**Entitlement**: `/user/read`



### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
typeURI | String | 
scriptURI | String | 
filterParams | String | 
groupFields | String | 
columnFields | String | 


### Return value

Type | Description
---- | -----------
RaptureCubeResult | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureCubeResult
*This is the result of a FilterCubeView.*

Field | Type
----- | ----
groupNames | List<String>
columnNames | List<String>
rows | List<RaptureCubeRow>

## runNativeQuery

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureQueryResult retVal = userApi.runNativeQuery(typeURI, repoType, queryParams);
```

```python
retVal = baseAPI.doUser_RunNativeQuery(typeURI, repoType, queryParams);
```

**Entitlement**: `/user/read`



### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
typeURI | String | 
repoType | String | 
queryParams | List<String> | 


### Return value

Type | Description
---- | -----------
RaptureQueryResult | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureQueryResult
*A return value from a native query.*

Field | Type
----- | ----
rows | List<JsonContent>

## runNativeFilterCubeView

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
RaptureCubeResult retVal = userApi.runNativeFilterCubeView(typeURI, repoType, queryParams, groupFields, columnFields);
```

```python
retVal = baseAPI.doUser_RunNativeFilterCubeView(typeURI, repoType, queryParams, groupFields, columnFields);
```

**Entitlement**: `/user/read`

Very much like a filter cube view, except that the initial content is taken from
a native query executed against a REP repository instead of running through the
viewsub system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
typeURI | String | 
repoType | String | 
queryParams | List<String> | 
groupFields | String | 
columnFields | String | 


### Return value

Type | Description
---- | -----------
RaptureCubeResult | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureCubeResult
*This is the result of a FilterCubeView.*

Field | Type
----- | ----
groupNames | List<String>
columnNames | List<String>
rows | List<RaptureCubeRow>

## isPermitted

```java
HttpUserApi userApi = new HttpUserApi(loginApi);
boolean retVal = userApi.isPermitted(apiCall, callParam);
```

```python
retVal = baseAPI.doUser_IsPermitted(apiCall, callParam);
```

**Entitlement**: `/everyone`

A method to check whether the current user is allowed to make the API call. Useful
for the UI so that it can determine whether or not to show a particular item.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
apiCall | String | 
callParam | String | 


### Return value

Type | Description
---- | -----------
boolean |