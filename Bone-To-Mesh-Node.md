# boneToMesh
Created by the boneToMesh command when used with the -constructionHistory flag. 

Attribute Name | Description | Attribute Type 
-------------- | -------------- | --------------
**inMesh** | Mesh against which the proxy geometry is projected. | mesh  
**boneLength** | Length of the bone down it's long axis. | double
**boneMatrix** | Matrix of the transform at the root of the bone. | matrix
**direction** | Axis of the bone along which the proxy geometry will be built. | enum
**directionMatrix** | Matrix used to project the vertices of the proxy geometry against _inMesh_. | matrix
**fillPartialLoops** | Behavior of filling in loops where some points did not intersect the mesh. Choices are No Fill, Shortest, Longest, Average, and Radius. | enum
**radius** | Distance from the bone the "fill" points will if _fillPartialLoops_ is set to "Radius". | double
**subdivisionsAxis** | Number of divisions the proxy geometry has along its circumference. | int
**subdivisionsHeight** | Number of divisions the proxy geometry has along its length. | int
**outMesh** | Proxy geometry. | mesh