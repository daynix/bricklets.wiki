## What is LeakMon

LeakMon (Leak Monitor) is a small standalone module that allows to monitor allocation and release of resources in application or driver. Very little code change is required in existing code base, as little as adding a couple of include directives, and calling LeakMon start/stop functions. By telling LeakMon what functions in your code allocate and release resources, it will tell you of any unreleased resources at the end of its operation and allow you to get a list of all allocated resources at any given moment.
Bricklet architecture and operation

## LeakMon bricklet concepts:

   * LeakMon bricklet allows to monitor resources in a C application.
   * Can be integrated into existing code base by implementing simple wrapper functions to alloc/free resource functions via macro substitution.
   * LeakMon is able to output a list of all allocated resources monitored by it.

## LeakMon components:
   * dnx_leakmon.h and dnx_leakmon.c files, implementing internal DB (ordered list) of resources.
   * dnx_leakmon_aux.h and dnx_leakmon_aux.c, implementation of wrapper functions to malloc and free.
   * queue.h, list implementation.
   * dnx_os.h, os interface used in leakmon bricklet.
   * dnx_os_linux.c linux implementation of the above interface.
   * test.c, a test application showing the usage of the bricklet.

## Step-by-step guide on bricklet integration
   * Add bricklet files to compilation. (without the test.c file, as this is only an example.)
   * Add a define to dnx_leakmon_aux.h that will be passed in compilation to monitor a specific resource.
   * Write wrapper functions to your allocate and free resource functions in dnx_leakmon_aux.c - ifdef them with the above define.
   * The allocate function should call dnx_add_res, and the free function should call the dnx_rem_res functions, before calling your original functions.
   * When calling dnx_add_res, you can specify an id for a specific resource, later, you will be able to get a list of only specific resource id's allocated.
   * Remember to undef your alloc/freefunctions in the beginning of this file, and put the include file of your functions after the undefs.
   * Call dnx_lm_start in the beggining of your monitored code, and dnx_lm_end at the...end.
   * You can call dnx_lm_enum to get a current list of all allocated resources, or you can choose a specific resource ID.
