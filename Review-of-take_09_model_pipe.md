Review of [take_09_model_pipe](https://github.com/i2mint/crude/blob/master/crude/extrude_crude/take_09_model_pipe.py).

# GUI

## CRUD elements/components

Need to have an "encapsulated" learner maker view instead of having it in the flat navigation bar (Minmaxscaler, Standardscaler, Pca). 

<img width="148" alt="image" src="https://user-images.githubusercontent.com/1906276/178047538-515c3e19-b5b7-4fbb-83c1-841771748591.png">

What I said above is applied to `action=CREATE` and `kind=LEARNER`, but the same goes for any `(action, kind)` pair. 
Kinds like chunkers, featurizers, or models, and actions like the CRUD ones. 

A backend proposal is to have an (meshed?) object that manages a given kind. 

This manager has a store (appropriate for that kind and context) along with sets of associated object/functions (possibly linked to specific CRUD methods of the store). In the example above, we could have a pickle store for learners, but to the creation of learners is associated a list of learner producers (i.e. factories; here just the classes themselves: Minmaxscaler, Standardscaler, Pca) that can subsequently be rendered to insert new objects in the store. 

Other examples of objects that could be associated to stores:
* producers (e.g. classes or factory methods/functions or deserializers/transformers that can transform uploaded bytes, say, into an object of needed kind)
* consumers (other objects/functions that can be use these stored objects), of which
    * object analyzers (produces some information about the stored objects)
    * visualizers
* binding information (any information that can be used to find or validate producers and consumers)

One UX proposal is to also have a way to access (a potentially partial; context-relevant) 
CRUD view for a particular kind if and when needed. 
For example, if a form needs a learner, we can access the learners through a dropdown,  
but also choose to go to a view with more possibilities:
* more information on the learners (characteristics)
* the possibility to create new learners (by uploading a file or creating one with a factory)


# Code

TODOs:
* Again, need for conditional fields
* Auto-suggestions and/or resolution of arg problems
* Find more systematic and automatic way to deal with arg names conflicting with Pydantic

* Make it easier to dispatch "function makers" like make_chunker and make_ffter

* param_to_mall_map maker (from list of strings or pairs thereof)
* automatic mall store enhancer
* Automatic output_store maker from DAG
* Automatic defaults from Enum (do the defaults even interact well with Enums?)