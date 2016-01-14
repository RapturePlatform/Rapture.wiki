# Question API

The question API allows control input to a decision process from clients (typically humans -- automated steps are better served by scripts).
## putTemplate

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
void retVal = questionApi.putTemplate(qTemplateURI, template);
```

```python
retVal = baseAPI.doQuestion_PutTemplate(qTemplateURI, template);
```

**Entitlement**: `/data/write/$f(qTemplateURI)`

Defines or redefines a question template.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
qTemplateURI | String | 
template | QTemplate | 


### Return value

Type | Description
---- | -----------
void | 


<aside class="notice">
Types used in this function
</aside>


#### QTemplate
*Template data for a Question object, as defined in the Question API.*

Field | Type
----- | ----
qtemplateURI | QTemplateURI
quorum | List(UserURI)
rule | AnswerRule
prompt | String
options | List(String)
form | List(QDetail)
reports | List(String)
timeout | Long

## getTemplate

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
QTemplate retVal = questionApi.getTemplate(qTemplateURI);
```

```python
retVal = baseAPI.doQuestion_GetTemplate(qTemplateURI);
```

**Entitlement**: `/data/read/$f(qTemplateURI)`

Retrieves a question template.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
qTemplateURI | String | 


### Return value

Type | Description
---- | -----------
QTemplate | 


<aside class="notice">
Types used in this function
</aside>


#### QTemplate
*Template data for a Question object, as defined in the Question API.*

Field | Type
----- | ----
qtemplateURI | QTemplateURI
quorum | List(UserURI)
rule | AnswerRule
prompt | String
options | List(String)
form | List(QDetail)
reports | List(String)
timeout | Long

## getQuestion

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
Question retVal = questionApi.getQuestion(questionURI);
```

```python
retVal = baseAPI.doQuestion_GetQuestion(questionURI);
```

**Entitlement**: `/data/read/$f(questionURI)`

Retrieve a question for a URI.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
questionURI | String | 


### Return value

Type | Description
---- | -----------
Question | 


<aside class="notice">
Types used in this function
</aside>


#### Question
*Main data for a Question API object.*

Field | Type
----- | ----
questionURI | QuestionURI
qtemplateURI | QTemplateURI
answer | String
priority | String
mapping | Map(String, String)
progress | ReplyProgress

## askQuestion

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
String retVal = questionApi.askQuestion(qTemplateURI, variables, callback);
```

```python
retVal = baseAPI.doQuestion_AskQuestion(qTemplateURI, variables, callback);
```

**Entitlement**: `/question/exec/$f(qTemplateURI)`

Asks a question using a template. The callback may not contain slashes.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
qTemplateURI | String | 
variables | Map<String,String> | 
callback | String | 


### Return value

Type | Description
---- | -----------
String |

## getQNotifications

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
List<QNotification> retVal = questionApi.getQNotifications(search);
```

```python
retVal = baseAPI.doQuestion_GetQNotifications(search);
```

**Entitlement**: `/data/read`

Lists what questions are pending for a given condition.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
search | QuestionSearch | 


### Return value

Type | Description
---- | -----------
List<QNotification> | 


<aside class="notice">
Types used in this function
</aside>


#### QuestionSearch
*Contains search results for questions.*

Field | Type
----- | ----
user | String
progress | ReplyProgress
sortOrder | String
timeStamp | Long

## getQNotificationURIs

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
List<String> retVal = questionApi.getQNotificationURIs(search);
```

```python
retVal = baseAPI.doQuestion_GetQNotificationURIs(search);
```

**Entitlement**: `/data/read`

Gets the URIs for a questionSearch.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
search | QuestionSearch | 


### Return value

Type | Description
---- | -----------
List<String> | 


<aside class="notice">
Types used in this function
</aside>


#### QuestionSearch
*Contains search results for questions.*

Field | Type
----- | ----
user | String
progress | ReplyProgress
sortOrder | String
timeStamp | Long

## answerQuestion

```java
HttpQuestionApi questionApi = new HttpQuestionApi(loginApi);
void retVal = questionApi.answerQuestion(questionURI, response, data);
```

```python
retVal = baseAPI.doQuestion_AnswerQuestion(questionURI, response, data);
```

**Entitlement**: `/data/read`

Attaches an answer to the given question.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
questionURI | String | 
response | String | 
data | Map<String,Object> | 


### Return value

Type | Description
---- | -----------
void |