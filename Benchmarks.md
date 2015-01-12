# Benchmarks #

They are ran with [Protractor](https://github.com/angular/protractor), a tool to perform e2e tests. They measure performances of ng2 code vs the equivalent in plain Javascript.  
Each benchmark is in fact a simple HTML page with a button for each scenario. Each button is clicked a given number of times. It is possible to force a GC between each run.  
After each iteration (i.e. a button click), the data presented in the report are computed based on the performance logs retrieved from the browser through the webdrivers.  
These data are:
- script: total duration of the JavaScript execution
- render: total duration of he rendering preocesses (RecalculateStyles, Layout, UpdateLayerTree, Paint, Rasterize, CompositeLayers)
- gcAmount: heap amount recovered in GC
- gcAmountInScript: heap amount recovered in GC from JavaScript execution
- gcTime: total time spent in GC

The benchmarks code is located im `modules/benchmarks` (ng2) and `modules/benchmarks_external` (ng1).  
Benchpress is the tool which runs and measures a single benchmark. It is available in `tools/benchpress`.

### Change detection ###
- baseline: creates a chain of 50k objects. Then it iterates over them with a while loop.
- ng2: creates a ChangeDetector from a RecordRange with 50k child RecordRange. Then it triggers a change detection on it.

### Questions ###
- [benchmarks.es6] Is there documentation about the record object retrieved from webdriver performance logs (type, data.usedHeapSizeDelta) ?