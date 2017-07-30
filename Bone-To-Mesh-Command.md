# boneToMesh
    
## Synopsis
```
boneToMesh
    [-axis string]
    [-bone string]
    [-constructionHistory boolean]
    [-fillPartialLoops short]
    [-length double]
    [-radius double]
    [-subdivisionsX int]
    [-subdivisionsY int]
    [-world boolean]
    [mesh]
```

boneToMesh is undoable, **NOT queryable**, **NOT queryable**, and **NOT editable**.

Creates proxy geometry by projecting vertices outward from the long axis of the specified bone. If `constructionHistory` is true, a boneToMesh node will be created as history for the proxy geometry.

## Examples
```
boneToMesh -bone shoulder_JNT body_geo
// shoulder_JNT_Mesh

boneToMesh -bone shoulder_JNT -constructionHistory body_geo
// shoulder_JNT_Mesh boneToMesh1
```