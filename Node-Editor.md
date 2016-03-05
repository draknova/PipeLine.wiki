# Introduction
The main logic of the project will be based on a nodal system. The node editor will be one of the main panel of the application. It will be use to control most of the elements of project such as render jobs or task dependency. 
In fact it will give access to all the logic of the application.


# What to do
It will require the development of two things: A logic system and a graphic representation of that system.
For each element of the logic a graphical version should be created.

## Logic
The node system, even if represented as a point cloud, can also be resumed as a simple folder hierarchy:
* Scene: Contain multiples nodes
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
