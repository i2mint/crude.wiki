Review of [take_09_model_pipe](https://github.com/i2mint/crude/blob/master/crude/extrude_crude/take_09_model_pipe.py).

# GUI

## CRUD elements/components

Need to have an "encapsulated" learner maker view instead of having it in the flat navigation bar (Minmaxscaler, Standardscaler, Pca). 

<img width="148" alt="image" src="https://user-images.githubusercontent.com/1906276/178047538-515c3e19-b5b7-4fbb-83c1-841771748591.png">

### Generalization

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

## Defaults (and a common smart default pattern)

<img width="233" alt="image" src="https://user-images.githubusercontent.com/1906276/178054298-0d9d6e3d-37f4-4583-a2f6-9b501330c7ab.png">

Should have a better `chk_size` default.

`chk_step` should have `chk_size` as default -- in python, you do that by setting `chk_step=None` and doing `chk_step = chk_step or chk_size`, but we need a way to implement this common smart default pattern in a GUI. More appropriate in a GUI would be to update the value of `chk_step` to be equal to `chk_size`. Problem with that is that if we then modify `chk_step` manually, we should make sure to turn of the "equal to chk_size" synching. Another way would be to display "equal to chk_size" as a default, or something like that...

## Hiding or soft-hiding arguments

<img width="218" alt="image" src="https://user-images.githubusercontent.com/1906276/178055027-a852126f-6cd1-408e-99cd-86cb13fe151a.png">


Perhaps we should hide the Method argument.

Another possibility; making it visible, for information, but disabling it (greying it out and making it immutable), with the possibility of activating it if the user really wants to. This allows the user to focus on what's important, but still have the possibility of more information and configuration. 

Another way to achieve this would be to hide all "extra configs" in a collapsable element. This liberates visual noise, but allow the user to voluntarily see and/or edit the "extras". 

## Store and mall views

Right now we have a function-full mall explorer:

<img width="243" alt="image" src="https://user-images.githubusercontent.com/1906276/178055839-02e21f56-60f7-4678-975c-e5a623bacf64.png">

But it's really not user friendly. Could do a lot better with not too much effort. This is a view component kind of work though.

## Smarter default save name

<img width="190" alt="image" src="https://user-images.githubusercontent.com/1906276/178056222-8a118d11-47a9-4d6a-a0e9-10783f31c770.png">

Save name default could be an aggregate of all string arguments. In this case could be:

```
fitted_model=poo_1,fvs=test_fvs
```

or 

```
poo_1__test_fvs
```

and dynamically change as the user changes `fitted_model` and `fvs`.

Again here, as in any dynamic handling of smart defaults in a GUI's form, we need to consider what should happen if the user enters an explicit value (we probably should deactivate the dynamic smart default).

Further, in this particular case, we know that not entering a save name (in reality, "entering an empty string") has the effect of indicating that the result of the computation shouldn't be saved.
* We should make it easy to change the default to "save with a default name"
* We could consider a more obvious UX that includes a checkbox (titled "Save"), with a default made only if the user actually wants to save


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