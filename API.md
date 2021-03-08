# Overview
TODO

# API list
* [(constructor)](https://github.com/igor-krechetov/hsmcpp/wiki/API#constructor)
* [(destructor)](https://github.com/igor-krechetov/hsmcpp/wiki/API#destructor)
* [initialize](https://github.com/igor-krechetov/hsmcpp/wiki/API#initialize)
* [registerState](https://github.com/igor-krechetov/hsmcpp/wiki/API#registerstate)
* [registerSubstate](https://github.com/igor-krechetov/hsmcpp/wiki/API#registersubstate)
* [registerTransition](https://github.com/igor-krechetov/hsmcpp/wiki/API#registertransition)
* [getCurrentState](https://github.com/igor-krechetov/hsmcpp/wiki/API#getcurrentstate)
* [transitionEx](https://github.com/igor-krechetov/hsmcpp/wiki/API#transitionex)
* [transition](https://github.com/igor-krechetov/hsmcpp/wiki/API#transition)
* [transitionWithQueueClear](https://github.com/igor-krechetov/hsmcpp/wiki/API#transitionwithqueueclear)
* [isTransitionPossible](https://github.com/igor-krechetov/hsmcpp/wiki/API#istransitionpossible)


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

## initialize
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

## registerState
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| state | const HsmStateEnum |  | TODO |
| handler | HsmHandlerClass* |  | TODO |
| onStateChanged | HsmStateChangedCallbackPtr_t |  | TODO |
| onEntering | HsmStateEnterCallbackPtr_t |  | TODO |
| onExiting | HsmStateExitCallbackPtr_t |  | TODO |

| Name | Type | Default | Description |
|---|:---:|:---|:---|
| state | const HsmStateEnum |  | TODO |
| onStateChanged | HsmStateChangedCallback_t |  | TODO |
| onEntering | HsmStateEnterCallback_t |  | TODO |
| onExiting | HsmStateExitCallback_t |  | TODO |
### thread safety
Not thread safe.

## registerSubstate
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| parent | const HsmStateEnum |  | TODO |
| substate | const HsmStateEnum |  | TODO |
| isEntryPoint | const bool | false | TODO |
### return value
TODO (bool)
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

| Name | Type | Default | Description |
|---|:---:|:---|:---|
| from | const HsmStateEnum |  | TODO |
| to | const HsmStateEnum |  | TODO |
| onEvent | const HsmEventEnum |  | TODO |
| transitionCallback | HsmTransitionCallback_t | nullptr | TODO |
| conditionCallback | HsmTransitionConditionCallback_t | nullptr | TODO |
### thread safety
Not thread safe.

## getCurrentState
TODO
### return value
TODO (HsmStateEnum)
### thread safety
Not thread safe.

## transitionEx
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| clearQueue | const bool |  | TODO |
| sync | const bool |  | TODO |
| args | Args... |  | TODO |
### return value
TODO (bool)
### thread safety
Safe to call from any thread.

## transition
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### thread safety
Safe to call from any thread.

## transitionWithQueueClear
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### thread safety
Safe to call from any thread.

## isTransitionPossible
TODO
### parameters
| Name | Type | Default | Description |
|---|:---:|:---|:---|
| event | const HsmEventEnum |  | TODO |
| args | Args... |  | TODO |
### return value
TODO (bool)
### thread safety
TODO
