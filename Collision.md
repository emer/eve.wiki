Two phases of collision:

* Broad: tree-based bounding boxes to prune most nodes -- key is that they include the velocity vector projected forward.

* Narrow: once few relevant nodes have been selected, detailed contact info.

