# How-To: Make a New Action

## Overview

The majority of the Behavior Tree workflow will be structuring the tree to achieve the AI logic that is desired and building custom Action nodes to execute. This guide aims to cover the process of building a new Action.

## Recommended Style Guidelines

These are not required. However, I recommend these style guidelines to help streamline your development
- Custom Behavior Tree Node scripts should be placed under `.../Scripts/BTNodes`
- Behavior Tree related scripts should start with `Bt`, such as `BtWander.cs`
  - This is for easy identification and to prevent clashes with other behaviors
- Place custom scripts into a namespace, such as `BTNodes`

## Building Action Nodes

### Creating the Script

To start, make a new script that inherits from `ActionNode`. Then, override the methods `OnStart`, `OnStop`, and `OnUpdate` as necessary.

### Example Starter Code

```csharp
using GeneralRed512.BehaviorTreeTool;

namespace BTNodes
{
    public class BtExample : ActionNode
    {
        protected override void OnStart(Tick tick)
        {
            throw new System.NotImplementedException();
        }

        protected override void OnStop(Tick tick)
        {
            throw new System.NotImplementedException();
        }

        protected override State OnUpdate(Tick tick)
        {
            throw new System.NotImplementedException();
        }
    }
}
```

### Overall Flow

Now that you have an Action Node, you’ll notice that there are 3 main functions that drive its behavior, `OnStart`, `OnStop`, and `OnUpdate`.

- `OnStart` is run **once** as soon as the action is **activated**
    - This is used for any setup behavior
    - It is called again on any subsequent activation of this node
    - **Example:** use it to reset the nodes internal timer
- `OnStop` is run **once** when the activation is **deactivating**
    - Use this for any tear-down behavior
    - It is called again on any subsequent activation of this node
    - This only happens if `OnUpdate` returns either `Success` or `Failure`
    - **Example:** Use it to cleanup tweeners, coroutines, and timers
- `OnUpdate` is run **on each tick** of the behavior tree and returns a `Node.State`
    - Use this for any behavior that controls the output of of the node
    - Returns either `Running`, `Success`, or `Failure`

## Action Node States

Action Nodes will always exist in one of three states after an update, `Running`, `Success`, or `Failure`. These states determine how the behavior tree proceeds with execution. `Success` and `Failure` are completion states and will end execution of that action node. Meanwhile, `Running` indicates that the action is incomplete and the behavior tree needs call another update on that action node.

- `Running` is used when the action is incomplete and another `OnUpdate` is necessary
    - This forces the behavior tree to return to the action to call another update on it
    - **Example:** a wait node that pauses the tree for a time
    - **Example:** waiting on a callback from a coroutine or other event
- `Success` is used to indicate the action was successfully completed
    - This will end the current action and communicate a success up the tree
    - **Example:** the action successfully moved the AI
    - **Example:** the action successfully detected the player
- `Failure` is used to indication action completed in a failure
    - This will end the current action and communicate a failure up the tree
    - **Example:** the action could not detect the player
    - **Example:** the action failed to retrieve something from the blackboard

## Properties

Serialized properties of the Action Node are accessible in the behavior tree editor. This is helpful for making more generic action nodes that contain parameterized behavior. For example, configuring the length of a raycast.

# What is Tick?

A `Tick` object is passed to each of the action node’s timeline callbacks. `Tick` simply represents a single given tick, or iteration, of the behavior tree and provides access to two things.

- `Target`: the owner of the behavior tree
    - This can be used to access properties of the behavior tree runner
- `Blackboard`: the behavior tree’s blackboard on that given tick

# What is a Blackboard?

The blackboard is a general-purpose dictionary for storing any kind of data that is to be retrieved by a key. It is mainly used for accessing different components or storing data that is to be accessed across nodes in the behavior tree. You will interact with the blackboard in three ways

- `Get<T>(string key)`: given a key and a type, attempts to return a wrapper containing the object; otherwise return an empty wrapper
    - You can access the data by accessing `result.value`
    - returns the wrapper containing either the data or null
- `Set<T>(string key, T value)`: given a key, type, and value, stores the provided value into the associated key
    - This will overwrite any data stored at the key
- `Remove(string key)`: given a key, removes the entry stored at that key
    - Returns whether the key was present in the blackboard