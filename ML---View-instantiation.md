# View instantiation #

The `View` is instantiated by `ProtoView` created during the compilation.  

1. Retrieves elements with bindings in the DOM, thanks to the `ng-binding` class (elementsWithBindings). The root is not part of this list, hence the offset mechanism in step 4.
2. Retrieves the view nodes. If the root is a <template> element, then all its children, else the root (viewNodes).
3. Creates a `View` instance, which instantiates a `DynamicChangeDetector` (generates `ChangeRecord` from `ProtoRecord` during the detection change).
4. Prepares a set of `List` for the init method by iterating over the `ElementBinder`: `elementInjectors, rootElementInjectors, textNodes, elementsWithPropertyBindings, viewPorts, preBuiltObjects, componentChildViews`. For each of them:
  - First, picks the targeted element (`rootElementClone` or one of the `elementsWithBindings`, based on the offset).
  - `elementInjectors` and `rootElementInjectors`: instantiate an `ElementInjector` if a `ProtoElementInjector ` is present. Adds it to elementInjectors , and to rootElementInjectors if the PEI has no parent.   
Note: element injectors form a tree, i.e. `ElementInjector extends TreeNode`, all of them have a reference to the host element injector. 
  - `elementsWithPropertyBindings`: adds the element to the list if the binder has the `hasElementPropertyBindings` flag
  - `textNodes`: adds DOM nodes zith text binding to the list, thanks to the textNodeIndices list of the binder
  - `componentChildViews`: if the binder contains a component directive: child view is intantiated, its `DynamicChangeDetector` is added as a child to the `DynamicChangeDetector` of the current view, creates a `LightDom` if needed, moves the nodes of the child view instance to the right location (shadow or light DOM of the element).
  - `viewPorts`: if the binder contains a template directive, instantiates a `Viewport`, with a reference to the parent's `LightDom` if any.
  - `preBuiltObjects`: if an `ElementInjector` was created, it adds a new `PreBuiltObjects` to the list.
  - Finally, adds the event listeners to the actual DOM node.
5. Inits the view, i.e. adds all the lists created above in it.