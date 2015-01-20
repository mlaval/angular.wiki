# View hydration #
Definition from the source code:
```
   * A dehydrated view is a state of the view that allows it to be moved around
   * the view tree, without incurring the cost of recreating the underlying
   * injectors and watch records.
   *
   * A dehydrated view has the following properties:
   *
   * - all element injectors are empty.
   * - all appInjectors are released.
   * - all viewports are empty.
   * - all context locals are set to null.
   * - the view context is null.
   *
   * A call to hydrate/dehydrate does not attach/detach the view from the view
   * tree.
```

## Hydration process ##
A `View` is hydrated with an `Injector` from DI, and a context, which is a JS object.  
The steps:  

1. The context of the `View` is created. If there are local variables, then the JS object is added as the parent of the `ContextWithVariableBindings`, otherwise the context is simply the JS object. This context is set in the `RecordRange`, which updates the context of each `Record` if it is an implicit receiver.
