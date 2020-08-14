Here explains the various details of how the plugin works.


## Scaling

This exporter has a default scale of 0.01 to shrink the model for multiple engines. Change in the export settings.



## Exporting actions

### Objects

the plugin is a slightly modified blender exporter to exclude .001 - .099 indexes in fbx export conversions.

For example you have objects Ob, Ob.001, Ob.002, Ob.003 and Ob.004. 

The exporter will convert all of their name into Ob.

This also applies to empties. 

### Materials

 It is not intended for the exporter to deal with duplicated materials, but it will attempts to sort out the confusion.

All indexed Materials for example - Ma, Ma.001, Ma.002, Ma.003 and Ma.004 will be treated as one material using the **data** of Ma.004.

But due to a known bug it will use the **name** Ma.004 instead of Ma as the material name.

To avoid this confusing interaction it is advised that you rename those duplicated materials if you wish to preserve multiple copies.

You could also **open a new document**, or do **Files > Clean up > Purge all (a few times)** to remove unused material duplicates to avoid it all together.


