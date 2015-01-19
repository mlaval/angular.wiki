# View instantiation #

The `View` is instantiated by `ProtoView` created during the compilation.  

- Retrieves elements wit bindings in the DOM, thanks to the `ng-binding` class (elementsWithBindings).
- Retrieves the view nodes. If the root is a <template> element, then all its children, else the root (viewNodes).
- Creates a `View` instance, which instantiates a `RecordRange`, which instantiates `Record`s thanks to the `ProtoRecordCreator` created during the compilation.
- Prepares a set a `List` for the init method by iterating over the `ElementBinder`: `elementInjectors, rootElementInjectors, textNodes, elementsWithPropertyBindings, viewPorts, preBuiltObjects, componentChildViews`. For each of them:
  - First, picks the targeted element (`rootElementClone` or one of the `elementsWithBindings`, based on the offset).
  - ElementInjectors
  - Add the event listeners to actual DOM node.