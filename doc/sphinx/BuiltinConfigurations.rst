Built-in profiling recipes
=========================================

Caliper includes built-in recipes for many common performance analysis
tasks. These recipes can be enabled through the :doc:`ConfigManagerAPI`
or the :doc:envvar:`CALI_CONFIG` environment variable.

Configuration String Syntax
-----------------------------------------

A configuration string for the `ConfigManager` class or `CALI_CONFIG` environment
variable is a comma-separated list of *recipe names* and *parameters*.

A *recipe* is the name of one of Caliper's built-in measurement recipes,
e.g. `runtime-report` or `event-trace`. Multiple recipes can be specified,
separated by comma.

Most recipes have optional parameters, e.g. `output` to name an output file.
Parameters can be specified as a list of key-value pairs in parentheses after the
recipe name, e.g. ``runtime-report(output=report.txt,io.bytes=true)``. For boolean
parameters, only the key needs to be added to enable it; for example,
`io.bytes` is equal to `io.bytes=true`.

Parameters can also be listed separately in the config string, outside of parentheses.
In that case, the parameter applies to *all* recipes, whereas parameters inside
parentheses only apply to the recipe where they are listed. For example, in
``runtime-report(io.bytes),spot,mem.highwatermark``, the `mem.highwatermark` option
will be active for runtime-report and spot, whereas `io.bytes`
will only be active for runtime-report. Recipes and parameters can be listed in
any order.

Here is a more complex example::

    runtime-report(output=stdout),profile.cuda,mem.highwatermark,event-trace(output=trace.cali,trace.io)

This will print a runtime profile to stdout, including CUDA API calls and memory
high-water marks in the profile, and write an event trace with region begin/end and I/O
operations into the trace.cali file.

Built-in recipes
-------------------------------

Run ``cali-query --help recipes`` for a list of available measurement recipes.
Run ``cali-query --help <recipe name>`` to see the options supported by the
given recipe.

Below is a list of built-in recipes. Note that depending on the Caliper
build configuration, not all recipes or options may be available in a
particular Caliper installation.

event-trace
   Record a trace of region enter/exit events in .cali format

runtime-profile
   Record a region time profile for processing with Hatchet or cali-query

runtime-report
   Print a time profile for annotated regions

sample-profile
   Record a sampling profile for processing with hatchet or cali-query

sample-report
   Print a sampling profile for the program

loop-report
   Print summary and time-series information for loops

mpi-report
   Print time spent in MPI functions

spot
   Record a time profile for the Spot web visualization framework.
