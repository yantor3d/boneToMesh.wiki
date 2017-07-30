# boneToMesh
Created by the boneToMesh command when used with the -constructionHistory flag. 

Attribute Name | Description | Attribute Type 
-------------- | -------------- | --------------
**inMesh** | Mesh against which the proxy geometry is projected. | mesh  
**boneMatrix** | Matrix of the transform at the root of the bone. | matrix
**directionMatrix** | Matrix used to project the vertices of the proxy geometry against _inMesh_. | matrix
**boneLength** | Length of the bone down it's long axis. | double
**subdivisionsAxis** | Number of divisions the proxy geometry has along its circumference. | int
**subdivisionsHeight** | Number of divisions the proxy geometry has along its length. | int
**direction** | Axis of the bone along which the proxy geometry will be built. | enum
**outMesh** | Proxy geometry. | mesh