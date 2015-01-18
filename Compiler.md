# Compiler

## Process
The compilation process takes a component and a DOM element as input. It returns a **`ProtoView`** object as the result.  
To build it, the process defines a set of steps which are recursively executed on each node of the DOM tree, from the root to the leafs. This is orchestrated by the `CompilePipeline` and the `CompileControl` classes.  
During the process, a temporary tree of `CompileElement` is built, matching the DOM tree. It is used to persist data from one step to the next ones.  
When processing a node, some steps can create additional `CompileElement` objects. They are processed once all children have been processed (see ViewSplitter).  
All the code is available in `core/src/compiler/pipeline` folder.

## Pipeline
1. ViewSplitter  
See [inline documentation](https://github.com/angular/angular/blob/master/modules/core/src/compiler/pipeline/view_splitter.js).  
Fills: isViewRoot, variableBindings, propertyBindings

2. PropertyBindingParser  
Parses the attributes of the element: bind-foo, let-foo, on-foo, [foo], (foo) and interpolation (foo="{{bar}}").  
Fills: propertyBindings, eventBindings, variableBindings.

3. DirectiveParser  
fdgd

4. TextInterpolationParser
5. ElementBindingMarker
6. ProtoViewBuilder
7. ProtoElementInjectorBuilder
8. ElementBinderBuilder