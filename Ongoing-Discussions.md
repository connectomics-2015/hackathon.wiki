##NeuroBabel

It would be great if skeletonization tools would export into a common format that is more expressive than SWC or NeuroML.  Alternative is a repository of scripts that convert from one tool into a &lsquo;standard&rsquo; data type in Python or Matlab or from one tool to another.

##Labels and Agglomeration

Label maps and scale levels as label multisets may be immutable assuming that labels/ supervoxels are small enough that all desired split boundaries are within reasonable proximity to an existing supervoxel boundary.  All subsequent agglomerations, such as watershed, Gala, or multicut, generate label to body assignments that can be used as supervoxels for agglomerations.

## Supervoxel Agglomeration (Labelmap)

Philipp describes Tobias' way of storing label multisets

https://github.com/saalfeldlab/bigcat/wiki/Dvid-Backend#supervoxelmultisetarray-storage-in-dvid-key-value-stores

Naive code for merge(body, bod) and split(label, body) in a dual hashmap in-memory store

https://github.com/saalfeldlab/bigcat/blob/labels/src/main/java/bdv/bigcat/SegmentBodyAssignment.java#L287-L414