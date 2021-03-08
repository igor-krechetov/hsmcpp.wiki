# Overview
TODO

# API list
* [(constructor)](https://github.com/igor-krechetov/hsmcpp/wiki/_new#constructor)
* [(destructor)](https://github.com/igor-krechetov/hsmcpp/wiki/_new#destructor)
* TODO

# API details

## (constructor)
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| initialState | const HsmStateEnum |  | Specifies initial state for HSM |
### thread safety
Can be created on any thread without limitations, but in general it's recommented to do it on the same thread where dispatcher was created.

## (destructor)
### thread safety
Since it uses unregisterEventHandler() method of event dispatcher it depends on it's implementation. Some dispatchers require their methods to be called from a single thread.
General recomendation would be to create and destroy HSM from a single thread.

## bool initialize()
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| dispatcher | const std::shared_ptr<IHsmEventDispatcher>& |  | TODO |
### return value
Returns FALSE in case of an error during HSM initialization. Possible reasons could be:
* dispatcher not provided
* failed to start dispatcher
### thread safety
Not thread safe.

## void registerState
  * const HsmStateEnum state
  * HsmHandlerClass* handler
  * HsmStateChangedCallbackPtr_t onStateChanged
  * HsmStateEnterCallbackPtr_t onEntering
  * HsmStateExitCallbackPtr_t onExiting

  * const HsmStateEnum state
  * HsmStateChangedCallback_t onStateChanged
  * HsmStateEnterCallback_t onEntering
  * HsmStateExitCallback_t onExiting
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
|  |  |  | TODO |
### return value
TODO
### thread safety
Not thread safe.

## bool registerSubstate
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| parent | const HsmStateEnum |  | TODO |
| substate | const HsmStateEnum |  | TODO |
| isEntryPoint | const bool | false | TODO |
### return value
TODO
### thread safety
Not thread safe.

## registerTransition
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| from | const HsmStateEnum |  | TODO |
| to | const HsmStateEnum |  | TODO |
| onEvent | const HsmEventEnum |  | TODO |
| handler | HsmHandlerClass* | nullptr | TODO |
| transitionCallback | HsmTransitionCallbackPtr_t | nullptr | TODO |
| conditionCallback | HsmTransitionConditionCallbackPtr_t | nullptr | TODO |
### thread safety
Not thread safe.

## void registerTransition
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| from | const HsmStateEnum |  | TODO |
| to | const HsmStateEnum |  | TODO |
| onEvent | const HsmEventEnum |  | TODO |
| transitionCallback | HsmTransitionCallback_t | nullptr | TODO |
| conditionCallback | HsmTransitionConditionCallback_t | nullptr | TODO |
### return value
TODO
### thread safety
Not thread safe.

## HsmStateEnum getCurrentState()
TODO
### return value
TODO
### thread safety
Not thread safe.

## bool transitionEx
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| clearQueue | const bool |  | TODO |
| sync | const bool |  | TODO |
| args | Args... |  | TODO |
### return value
TODO
### thread safety
Safe to call from any thread.

## void transition
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### return value
TODO
### thread safety
Safe to call from any thread.

## void transitionWithQueueClear
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### return value
TODO
### thread safety
Safe to call from any thread.

## bool isTransitionPossible
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### return value
TODO
### thread safety
TODO
