# Introduction
The main logic of the project will be based on a nodal system. Later accessible by an interface name node editor. But it's important that the tool can work by it self without using any interface (offering more flexibility and control).

To achieve that, we will need to build a core library, defining the node and the logic to evaluate it.

This core will be then completed by a graphic library, converting most of the element to QT elements.

## Logic
The node system, even if represented as a point cloud, can also be resumed as a simple folder hierarchy:
* Scene: Root, contain multiples default nodes
* Nodes: Which can contain other nodes, or simply be a function
* ParameterGroup: Which can contain all the parameters
* Parameter: Contain the values
* Keyframe: Advanced representation of the value

Those 5 elements will be the main object to develop as core of the application

## Object definition
### Scene
Like a node but with locked function
* Children

### Node
* Name
* Function
* Inputs / Outputs
* ParameterGroup

### ParameterGroup
Defined by the function & custom user parameters
* ListOfParameter

### Parameter
* Name
* Label
* Keyframe
* Flag (lock/disable/hidden)

### Keyframe
* Value
* Expression
