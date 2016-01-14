# Entitlement API

Entitlements are a very important part of the security of Rapture, and the Entitlement API is the way in which information about these entitlements is updated. The API is of course protected by the same entitlements system, so care must be taken to not remove your own entitlement to this API through the use of this API.
Concepts/Terminology
User - A user represents a person who is making calls to Rapture or an application that is making calls to Rapture. A user is a single entity with a username/password who needs access to Rapture.
Group - A group represents a collection of users.
Entitlement - An entitlement is a named permission that has associated with it 0 or more groups. If an entitlement has no groups associated with it, it is essentially open, and any defined user in Rapture can access it. If an entitlement has at least 1 group associated with it, any user wishing to access the resource protected by this entitlement, must be a member of one of the associated groups.

Each API call within Rapture is associated with an entitlement path, and when users wish to execute that API call they are checked to see if they are a member of that entitlement (by seeing which groups they are members of). Some API calls have dynamic entitlements, where the full name of the entitlement is derived from the URI of the object that the method uses. For example, a method that writes a document to a specific URI can use that URI as part of the entitlement. 

If an entitlement with the specified name exists, then it is used; otherwise the full entitlement path is truncated one part at a time until an entitlement is found.
## getEntitlements

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
List<RaptureEntitlement> retVal = entitlementApi.getEntitlements();
```

```python
retVal = baseAPI.doEntitlement_GetEntitlements();
```

**Entitlement**: `/admin/ent`

This method is used to retrieve all of the entitlements defined in Rapture.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<RaptureEntitlement> |

## getEntitlement

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlement retVal = entitlementApi.getEntitlement(entitlementName);
```

```python
retVal = baseAPI.doEntitlement_GetEntitlement(entitlementName);
```

**Entitlement**: `/admin/ent`

Retrieves a single entitlement, or null if not found.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlement | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlement
*The base object used by the entitlements API.*

Field | Type
----- | ----
name | String
entType | EntitlementType
groups | Set<String>

## getEntitlementByAddress

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlement retVal = entitlementApi.getEntitlementByAddress(entitlementURI);
```

```python
retVal = baseAPI.doEntitlement_GetEntitlementByAddress(entitlementURI);
```

**Entitlement**: `/admin/ent`

Retrieves a single entitlement by using its URI.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementURI | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlement | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlement
*The base object used by the entitlements API.*

Field | Type
----- | ----
name | String
entType | EntitlementType
groups | Set<String>

## getEntitlementGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlementGroup retVal = entitlementApi.getEntitlementGroup(groupName);
```

```python
retVal = baseAPI.doEntitlement_GetEntitlementGroup(groupName);
```

**Entitlement**: `/admin/ent`

Retrieves a single entitlement group.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlementGroup | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlementGroup
*A named collection of users who share any entitlements assigned to the group, as long as they remain members of the group.*

Field | Type
----- | ----
name | String
users | Set<String>
dynamicEntitlementClassName | String

## getEntitlementGroupByAddress

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlementGroup retVal = entitlementApi.getEntitlementGroupByAddress(groupURI);
```

```python
retVal = baseAPI.doEntitlement_GetEntitlementGroupByAddress(groupURI);
```

**Entitlement**: `/admin/ent`

Retrieves a single entitlement group from its URI.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupURI | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlementGroup | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlementGroup
*A named collection of users who share any entitlements assigned to the group, as long as they remain members of the group.*

Field | Type
----- | ----
name | String
users | Set<String>
dynamicEntitlementClassName | String

## getEntitlementGroups

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
List<RaptureEntitlementGroup> retVal = entitlementApi.getEntitlementGroups();
```

```python
retVal = baseAPI.doEntitlement_GetEntitlementGroups();
```

**Entitlement**: `/admin/ent`

This method returns all of the entitlement groups defined in the Rapture environment.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<RaptureEntitlementGroup> |

## addEntitlement

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlement retVal = entitlementApi.addEntitlement(entitlementName, initialGroup);
```

```python
retVal = baseAPI.doEntitlement_AddEntitlement(entitlementName, initialGroup);
```

**Entitlement**: `/admin/ent`

This method adds a new entitlement, specifying an initial group that should be assigned
to this entitlement. The reason for assigning an initial group is to prevent lock
out.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementName | String | 
initialGroup | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlement | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlement
*The base object used by the entitlements API.*

Field | Type
----- | ----
name | String
entType | EntitlementType
groups | Set<String>

## addGroupToEntitlement

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlement retVal = entitlementApi.addGroupToEntitlement(entitlementName, groupName);
```

```python
retVal = baseAPI.doEntitlement_AddGroupToEntitlement(entitlementName, groupName);
```

**Entitlement**: `/admin/ent`

This method is used to add an entitlement group to an entitlement.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementName | String | 
groupName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlement | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlement
*The base object used by the entitlements API.*

Field | Type
----- | ----
name | String
entType | EntitlementType
groups | Set<String>

## removeGroupFromEntitlement

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlement retVal = entitlementApi.removeGroupFromEntitlement(entitlementName, groupName);
```

```python
retVal = baseAPI.doEntitlement_RemoveGroupFromEntitlement(entitlementName, groupName);
```

**Entitlement**: `/admin/ent`

This method reverses the act of adding a group to an entitlement.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementName | String | 
groupName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlement | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlement
*The base object used by the entitlements API.*

Field | Type
----- | ----
name | String
entType | EntitlementType
groups | Set<String>

## deleteEntitlement

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
void retVal = entitlementApi.deleteEntitlement(entitlementName);
```

```python
retVal = baseAPI.doEntitlement_DeleteEntitlement(entitlementName);
```

**Entitlement**: `/admin/ent`

This method removes an entitlement entirely from the system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
entitlementName | String | 


### Return value

Type | Description
---- | -----------
void |

## deleteEntitlementGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
void retVal = entitlementApi.deleteEntitlementGroup(groupName);
```

```python
retVal = baseAPI.doEntitlement_DeleteEntitlementGroup(groupName);
```

**Entitlement**: `/admin/ent`

This method removes an entitlement group from the system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupName | String | 


### Return value

Type | Description
---- | -----------
void |

## addEntitlementGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlementGroup retVal = entitlementApi.addEntitlementGroup(groupName);
```

```python
retVal = baseAPI.doEntitlement_AddEntitlementGroup(groupName);
```

**Entitlement**: `/admin/ent`

This method adds a new entitlement group to the system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlementGroup | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlementGroup
*A named collection of users who share any entitlements assigned to the group, as long as they remain members of the group.*

Field | Type
----- | ----
name | String
users | Set<String>
dynamicEntitlementClassName | String

## addUserToEntitlementGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlementGroup retVal = entitlementApi.addUserToEntitlementGroup(groupName, userName);
```

```python
retVal = baseAPI.doEntitlement_AddUserToEntitlementGroup(groupName, userName);
```

**Entitlement**: `/admin/ent`

This method adds a user to an existing entitlement group. The user will then have
all of the privileges (entitlements) associated with that group.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupName | String | 
userName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlementGroup | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlementGroup
*A named collection of users who share any entitlements assigned to the group, as long as they remain members of the group.*

Field | Type
----- | ----
name | String
users | Set<String>
dynamicEntitlementClassName | String

## removeUserFromEntitlementGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
RaptureEntitlementGroup retVal = entitlementApi.removeUserFromEntitlementGroup(groupName, userName);
```

```python
retVal = baseAPI.doEntitlement_RemoveUserFromEntitlementGroup(groupName, userName);
```

**Entitlement**: `/admin/ent`

This method reverses the act of the adding a user to a group.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupName | String | 
userName | String | 


### Return value

Type | Description
---- | -----------
RaptureEntitlementGroup | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureEntitlementGroup
*A named collection of users who share any entitlements assigned to the group, as long as they remain members of the group.*

Field | Type
----- | ----
name | String
users | Set<String>
dynamicEntitlementClassName | String

## findEntitlementsByUser

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
List<RaptureEntitlement> retVal = entitlementApi.findEntitlementsByUser(username);
```

```python
retVal = baseAPI.doEntitlement_FindEntitlementsByUser(username);
```

**Entitlement**: `/admin/ent`

Convenience method to get all the entitlements for a user


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
username | String | 


### Return value

Type | Description
---- | -----------
List<RaptureEntitlement> |

## findEntitlementsByGroup

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
List<RaptureEntitlement> retVal = entitlementApi.findEntitlementsByGroup(groupname);
```

```python
retVal = baseAPI.doEntitlement_FindEntitlementsByGroup(groupname);
```

**Entitlement**: `/admin/ent`

Convenience method to get all the entitlements for a group


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
groupname | String | 


### Return value

Type | Description
---- | -----------
List<RaptureEntitlement> |

## findEntitlementsBySelf

```java
HttpEntitlementApi entitlementApi = new HttpEntitlementApi(loginApi);
List<RaptureEntitlement> retVal = entitlementApi.findEntitlementsBySelf();
```

```python
retVal = baseAPI.doEntitlement_FindEntitlementsBySelf();
```

**Entitlement**: `/everyone`

Convenience method to get all entitlements for the current user


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<RaptureEntitlement> |