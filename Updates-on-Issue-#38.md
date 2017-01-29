Issue #38 will essentially setup a new project in blinky: `blinky-config` that will allow for easy configuration of the instrumenter and profiler in `blinky-core`. 

The primary class of interest to anyone reading these updates should be the following class: [`org/spideruci/analysis/statik/instrumentation/Deputy`](https://github.com/spideruci/blinky/blob/master/blinky-core/src/org/spideruci/analysis/statik/instrumentation/Deputy.java).

Specifically, the static public fields in this class are used by multiple classes under the `org/spideruci/analysis` namespace to support the instrumentation and profiling capabilities afforded by `blinky-core` project.