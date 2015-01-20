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
A `View` is hydrated with an app `Injector` from DI, a host `ElementInjector`, and a context, which is a JS object.  
The steps:  

1. The context of the `View` is created. If there are local variables, then the JS object is added as the parent of the `ContextWithVariableBindings`, otherwise the context is simply the JS object. This context is set in the `RecordRange`, which updates the context of each `Record` if it is an implicit receiver, setting it as enabled.
2. Hydrates all `ViewPorts` with the `Injector` and the host `ElementInjector`. They are just kept internally in order to be available to hydrate nested views.
3. For each `ElementBinder` in the `ProtoView`:
  - Sets a shadowDomAppInjector which is a child of the app injector if there is a component directive and some services defined for this component, the app injector if there is a componenet directive but no service, null otherwise.
  - Instantiates the directives of each `ElementInjector`. It is done passing the app injector, the shadowDomAppInjector  and a `PreBuiltObjects` object.
  - Hydrates the component child view, if any. The component itself is used as the context here.
4. For each `ElementBinder` in the `ProtoView`, if the view is linked to a `LightDom` through a `PreBuiltObjects`, launch the lightDom.redistribute() process (?).
