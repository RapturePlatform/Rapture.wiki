# Pipeline API

The Pipeline Api is used to configure the Rapture System pipeline for running tasks within a cluster of Rapture Servers.
## removeServerCategory

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.removeServerCategory(category);
```

```python
retVal = baseAPI.doPipeline_RemoveServerCategory(category);
```

**Entitlement**: `/admin/main`

Deletes a given category.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 


### Return value

Type | Description
---- | -----------
void |

## getServerCategories

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<String> retVal = pipelineApi.getServerCategories();
```

```python
retVal = baseAPI.doPipeline_GetServerCategories();
```

**Entitlement**: `/admin/main`

List server categories.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<String> |

## getBoundExchanges

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<CategoryQueueBindings> retVal = pipelineApi.getBoundExchanges(category);
```

```python
retVal = baseAPI.doPipeline_GetBoundExchanges(category);
```

**Entitlement**: `/admin/main`

Get bound exchanges for a category


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 


### Return value

Type | Description
---- | -----------
List<CategoryQueueBindings> |

## deregisterPipelineExchange

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.deregisterPipelineExchange(name);
```

```python
retVal = baseAPI.doPipeline_DeregisterPipelineExchange(name);
```

**Entitlement**: `/admin/main`

Removes an exchange.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
name | String | 


### Return value

Type | Description
---- | -----------
void |

## getExchanges

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<String> retVal = pipelineApi.getExchanges();
```

```python
retVal = baseAPI.doPipeline_GetExchanges();
```

**Entitlement**: `/admin/main`

Retrieves all registered exchanges.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<String> |

## getExchange

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
RaptureExchange retVal = pipelineApi.getExchange(name);
```

```python
retVal = baseAPI.doPipeline_GetExchange(name);
```

**Entitlement**: `/admin/main`

Retrieves an exchange object by name.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
name | String | 


### Return value

Type | Description
---- | -----------
RaptureExchange | 


<aside class="notice">
Types used in this function
</aside>


#### RaptureExchange
*A RaptureExchange is the coordination point for a task based pipeline.
  
 Clients put RapturePipelineTask instances onto an exchange, which then routes
 that task to a set of queues that are then consumed.
  
 This class defines the config of an exchange *

Field | Type
----- | ----
domain | String
name | String
exchangeType | RaptureExchangeType
queueBindings | List(RaptureExchangeQueue)

## publishMessageToCategory

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.publishMessageToCategory(task);
```

```python
retVal = baseAPI.doPipeline_PublishMessageToCategory(task);
```

**Entitlement**: `/admin/main`

Publishes a message. This message will be published to the category specified in
the RapturePipelineTask object.   If no category is specified, an error is thrown.
This type of message should be handled by only one of   the servers belonging to
this category; in other words, it is not a broadcast.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
task | RapturePipelineTask | 


### Return value

Type | Description
---- | -----------
void | 


<aside class="notice">
Types used in this function
</aside>


#### RapturePipelineTask
*Represents a task that has been submitted to the Rapture pipeline. Includes the task's status, type, and categories associated with it.*

Field | Type
----- | ----
status | PipelineTaskStatus
taskType | PipelineTaskType
priority | int
categoryList | List<String>
taskId | String
content | String
contentType | String
epoch | Long

## broadcastMessageToCategory

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.broadcastMessageToCategory(task);
```

```python
retVal = baseAPI.doPipeline_BroadcastMessageToCategory(task);
```

**Entitlement**: `/admin/main`

This message will be broadcasted to all servers belonging to the category specified
in the RapturePipelineTaskobject. If no category is specified, an error is thrown.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
task | RapturePipelineTask | 


### Return value

Type | Description
---- | -----------
void | 


<aside class="notice">
Types used in this function
</aside>


#### RapturePipelineTask
*Represents a task that has been submitted to the Rapture pipeline. Includes the task's status, type, and categories associated with it.*

Field | Type
----- | ----
status | PipelineTaskStatus
taskType | PipelineTaskType
priority | int
categoryList | List<String>
taskId | String
content | String
contentType | String
epoch | Long

## broadcastMessageToAll

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.broadcastMessageToAll(task);
```

```python
retVal = baseAPI.doPipeline_BroadcastMessageToAll(task);
```

**Entitlement**: `/admin/main`

This message will be broadcasted to all servers connected to the pipeline system.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
task | RapturePipelineTask | 


### Return value

Type | Description
---- | -----------
void | 


<aside class="notice">
Types used in this function
</aside>


#### RapturePipelineTask
*Represents a task that has been submitted to the Rapture pipeline. Includes the task's status, type, and categories associated with it.*

Field | Type
----- | ----
status | PipelineTaskStatus
taskType | PipelineTaskType
priority | int
categoryList | List<String>
taskId | String
content | String
contentType | String
epoch | Long

## getStatus

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
PipelineTaskStatus retVal = pipelineApi.getStatus(taskId);
```

```python
retVal = baseAPI.doPipeline_GetStatus(taskId);
```

**Entitlement**: `/admin/main`

Gets the status for a published RapturePipelineTask.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
taskId | String | 


### Return value

Type | Description
---- | -----------
PipelineTaskStatus | 


<aside class="notice">
Types used in this function
</aside>


#### PipelineTaskStatus
*Contains details about the current tasks on a pipeline.*

Field | Type
----- | ----
currentState | PipelineTaskState
taskId | String
relatedTaskId | String
creationTime | Date
startExecutionTime | Date
endExecutionTime | Date
suspensionCount | int
output | List(String)

## queryTasks

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<RapturePipelineTask> retVal = pipelineApi.queryTasks(query);
```

```python
retVal = baseAPI.doPipeline_QueryTasks(query);
```

**Entitlement**: `/admin/main`

Queries for pipeline statuses.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
query | String | 


### Return value

Type | Description
---- | -----------
List<RapturePipelineTask> |

## queryTasksOld

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<RapturePipelineTask> retVal = pipelineApi.queryTasksOld(query);
```

```python
retVal = baseAPI.doPipeline_QueryTasksOld(query);
```

**Entitlement**: `/admin/main`

Queries for pipeline statuses.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
query | TableQuery | 


### Return value

Type | Description
---- | -----------
List<RapturePipelineTask> | 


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

## getLatestTaskEpoch

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
Long retVal = pipelineApi.getLatestTaskEpoch();
```

```python
retVal = baseAPI.doPipeline_GetLatestTaskEpoch();
```

**Entitlement**: `/admin/main`

On the task information, get the latest epoch (the maximum message id).


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
Long |

## drainPipeline

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.drainPipeline(exchange);
```

```python
retVal = baseAPI.doPipeline_DrainPipeline(exchange);
```

**Entitlement**: `/admin/main`

Drain an exchange - remove all messages.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
exchange | String | 


### Return value

Type | Description
---- | -----------
void |

## registerExchangeDomain

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.registerExchangeDomain(domainURI, config);
```

```python
retVal = baseAPI.doPipeline_RegisterExchangeDomain(domainURI, config);
```

**Entitlement**: `/admin/main`

Registers a new exchange domain.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
domainURI | String | 
config | String | 


### Return value

Type | Description
---- | -----------
void |

## deregisterExchangeDomain

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.deregisterExchangeDomain(domainURI);
```

```python
retVal = baseAPI.doPipeline_DeregisterExchangeDomain(domainURI);
```

**Entitlement**: `/admin/main`

Removes an exchange domain.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
domainURI | String | 


### Return value

Type | Description
---- | -----------
void |

## getExchangeDomains

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
List<String> retVal = pipelineApi.getExchangeDomains();
```

```python
retVal = baseAPI.doPipeline_GetExchangeDomains();
```

**Entitlement**: `/admin/main`

Retrieves all registered exchange domains.


### Function Parameters

This function takes no parameters.
### Return value

Type | Description
---- | -----------
List<String> |

## setupStandardCategory

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.setupStandardCategory(category);
```

```python
retVal = baseAPI.doPipeline_SetupStandardCategory(category);
```

**Entitlement**: `/admin/main`

Sets up the default queue-exchanges and bindings for a given category.


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
category | String | 


### Return value

Type | Description
---- | -----------
void |

## makeRPC

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
Map<String,Object> retVal = pipelineApi.makeRPC(queueName, fnName, params, timeoutInSeconds);
```

```python
retVal = baseAPI.doPipeline_MakeRPC(queueName, fnName, params, timeoutInSeconds);
```

**Entitlement**: `/user/call`

Make an RPC call using a pair of queues on the pipeline of the default exchange.
I notice that the exchange is removed from the above call which seems to be a bit
of a regression


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
queueName | String | 
fnName | String | 
params | Map<String,Object> | 
timeoutInSeconds | Long | 


### Return value

Type | Description
---- | -----------
Map<String,Object> |

## createTopicExchange

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.createTopicExchange(domain, exchange);
```

```python
retVal = baseAPI.doPipeline_CreateTopicExchange(domain, exchange);
```

**Entitlement**: `/admin/main`

Create a topic exchange that can be used to pub/sub on


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
domain | String | 
exchange | String | 


### Return value

Type | Description
---- | -----------
void |

## publishTopicMessage

```java
HttpPipelineApi pipelineApi = new HttpPipelineApi(loginApi);
void retVal = pipelineApi.publishTopicMessage(domain, exchange, topic, message);
```

```python
retVal = baseAPI.doPipeline_PublishTopicMessage(domain, exchange, topic, message);
```

**Entitlement**: `/admin/main`

Publish on topic exchange (Subscription has to go low level)


### Function Parameters

Parameter | Type | Description
--------- | ---- | -----------
domain | String | 
exchange | String | 
topic | String | 
message | String | 


### Return value

Type | Description
---- | -----------
void |