##NeuroBabel

It would be great if skeletonization tools would export into a common format that is more expressive than SWC or NeuroML.  Alternative is a repository of scripts that convert from one tool into a &lsquo;standard&rsquo; data type in Python or Matlab or from one tool to another.

##Labels and Agglomeration

Label maps and scale levels as label multisets may be immutable assuming that labels/ supervoxels are small enough that all desired split boundaries are within reasonable proximity to an existing supervoxel boundary.  All subsequent agglomerations, such as watershed, Gala, or multicut, generate label to body assignments that can be used as supervoxels for agglomerations.