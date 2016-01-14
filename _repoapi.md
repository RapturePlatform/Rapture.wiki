# Repo API

The Repo API is used to interact with documents in the system.

<aside class="warning">
This api is deprecated: "The Repo API is being eliminated"
</aside>
## getContent

```java
HttpRepoApi repoApi = new HttpRepoApi(loginApi);
ContentEnvelope retVal = repoApi.getContent(raptureURI);
```

```python
retVal = baseAPI.doRepo_GetContent(raptureURI);
```

<aside class="warning">
This function is deprecated: "The Repo API is being eliminated"
</aside>

**Entitlement**: `/repo/getcontent`

Retrieve the content given a documentURI


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
raptureURI | String | 


### Return value

Type | Description
---- | -----------
ContentEnvelope | 


<aside class="notice">
Types used in this function
</aside>


#### ContentEnvelope
*Describes the content of a repository.*

Field | Type
----- | ----
headers | Map(String, String)
content | Object
contentType | String
raptureURI | String

## putContent

```java
HttpRepoApi repoApi = new HttpRepoApi(loginApi);
void retVal = repoApi.putContent(raptureURI, content, comment);
```

```python
retVal = baseAPI.doRepo_PutContent(raptureURI, content, comment);
```

<aside class="warning">
This function is deprecated: "The Repo API is being eliminated"
</aside>

**Entitlement**: `/repo/putcontent`

Store the content supplied at the document URI given. Existing content will be overwritten
at this URI, but the previous version may be stored if the underlying repository
supports it


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
raptureURI | String | 
content | Object | 
comment | String | 


### Return value

Type | Description
---- | -----------
void |

## deleteContent

```java
HttpRepoApi repoApi = new HttpRepoApi(loginApi);
void retVal = repoApi.deleteContent(raptureURI, comment);
```

```python
retVal = baseAPI.doRepo_DeleteContent(raptureURI, comment);
```

<aside class="warning">
This function is deprecated: "The Repo API is being eliminated"
</aside>

**Entitlement**: `/user/delete/$f(raptureURI)`

Remove a document from the system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
raptureURI | String | 
comment | String | 


### Return value

Type | Description
---- | -----------
void |