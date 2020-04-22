Thanks to **mcd500**, he removed the requirement for PCIe and patched the Linux source accordingly.

To build the bitstream, follow the guide that doesn't require the PCI Express Gen1/2/3 FMC Module at https://github.com/sifive/freedom/tree/master (my bitstream is synthesized from ver `943ab4a` with Vivado 2016.4 @ 5.4.33-3-MANJARO)

To build the kernel, as [mentioned here](https://github.com/sifive/freedom/issues/131#issuecomment-525746338), the step is:

```shell
$ git clone https://github.com/mcd500/freedom-u-sdk.git
$ cd freedom-u-sdk
$ git checkout linux_u500vc707devkit_config
$ git submodule update --init --recursive
$ make BOARD=vc707devkit_nopci -j `nproc`
$ sudo make DISK=/dev/sd_card_location  vc707-sd-write
```

My kernel is compiled from ver `db8c803`.

FYI if you don't have `riscv64-unknown-linux-gnu-gcc` version 7.x, just left RISCV environment variable empty and the appropriate riscv-gnu-toolchain will be built.

I met 5 issues during building, here is the solution:

### 1. [GDB] doesn't compile with Python 3.7+
https://github.com/riscv/riscv-tools/issues/248

https://sourceware.org/bugzilla/show_bug.cgi?id=23252

At `freedom-u-sdk/riscv-gnu-toolchain/riscv-binutils-gdb`, patch:
```diff
diff --git a/gdb/python/python.c b/gdb/python/python.c
index be92f36b6e..79054ae7c1 100644
--- a/gdb/python/python.c
+++ b/gdb/python/python.c
@@ -1520,6 +1520,17 @@ finalize_python (void *ignore)
 }
 #endif
 
+#ifdef IS_PY3K
+/* This is called via the PyImport_AppendInittab mechanism called
+   during initialization, to make the built-in _gdb module known to
+   Python.  */
+PyMODINIT_FUNC
+init__gdb_module (void)
+{
+  return PyModule_Create (&python_GdbModuleDef);
+}
+#endif
+
 /* Provide a prototype to silence -Wmissing-prototypes.  */
 extern initialize_file_ftype _initialize_python;
 
@@ -1570,6 +1581,7 @@ do_start_initialization ()
      remain alive for the duration of the program's execution, so
      it is not freed after this call.  */
   Py_SetProgramName (progname_copy);
+  PyImport_AppendInittab ("_gdb", init__gdb_module);
 #else
   Py_SetProgramName (progname);
 #endif
@@ -1579,9 +1591,10 @@ do_start_initialization ()
   PyEval_InitThreads ();
 
 #ifdef IS_PY3K
-  gdb_module = PyModule_Create (&python_GdbModuleDef);
+  //gdb_module = PyModule_Create (&python_GdbModuleDef);
   /* Add _gdb module to the list of known built-in modules.  */
-  _PyImport_FixupBuiltin (gdb_module, "_gdb");
+  //_PyImport_FixupBuiltin (gdb_module, "_gdb");
+  gdb_module = PyImport_ImportModule ("_gdb");
 #else
   gdb_module = Py_InitModule ("_gdb", python_GdbMethods);
 #endif
```


### 2. [GDB] out of sync to guile 
https://github.com/sifive/freedom-e-sdk/issues/83

https://github.com/riscv/riscv-gnu-toolchain/pull/247/commits

At `freedom-u-sdk/`, patch:

```diff
diff --git a/Makefile b/Makefile
index e188a1b..4876d5a 100644
--- a/Makefile
+++ b/Makefile
@@ -82,6 +82,7 @@ $(toolchain_dest)/bin/$(target)-gcc: $(toolchain_srcdir)
                --prefix=$(toolchain_dest) \
                --with-arch=$(ISA) \
                --with-abi=$(ABI) \
+               --without-guile \
                --enable-linux
        $(MAKE) -C $(toolchain_wrkdir)
        sed 's/^#define LINUX_VERSION_CODE.*/#define LINUX_VERSION_CODE 263682/' -i $(toolchain_dest)/sysroot/usr/include/linux/version.h
```

### 3. [GCC] compilation error with isl >= 0.20

https://gcc.gnu.org/bugzilla/show_bug.cgi?id=86724

https://github.com/Homebrew/homebrew-core/pull/30639

At `freedom-u-sdk/riscv-gnu-toolchain/riscv-gcc`, patch:

```diff
diff --git a/gcc/graphite.h b/gcc/graphite.h
index d22c4f2693f..e69edf2ae15 100644
--- a/gcc/graphite.h
+++ b/gcc/graphite.h
@@ -37,6 +37,8 @@ along with GCC; see the file COPYING3.  If not see
 #include <isl/schedule.h>
 #include <isl/ast_build.h>
 #include <isl/schedule_node.h>
+#include <isl/id.h>
+#include <isl/space.h>
 
 typedef struct poly_dr *poly_dr_p;
```

### 4. [buildroot-m4/bison] fail to build with glibc > 2.28

https://github.com/sifive/freedom-u-sdk/issues/74

https://git.busybox.net/buildroot/commit/?id=c48f8a64626c60bd1b46804b7cf1a699ff53cdf3 (patch for m4)

https://git.busybox.net/buildroot/commit/?id=373ac58b82d2430b745e90c7c8b39e319949882a (patch for bison, this commit also contains the m4 commit) 

As buildroot will download the package by it's name and version, just apply the patch to the package folder:

At `freedom-u-sdk/`, run:

```shell
$ wget https://git.busybox.net/buildroot/snapshot/buildroot-373ac58b82d2430b745e90c7c8b39e319949882a.tar.gz
$ tar xzf buildroot-373ac58b82d2430b745e90c7c8b39e319949882a.tar.gz
# apply patch for m4
cp -frv buildroot-373ac58b82d2430b745e90c7c8b39e319949882a/package/m4/* buildroot/package/m4/
# apply patch for bison
cp -frv buildroot-373ac58b82d2430b745e90c7c8b39e319949882a/package/bison/* buildroot/package/bison/
```

### 5. [buildroot-libtirpc] cannot find header rpc/types.h, etc.

http://buildroot-busybox.2317881.n4.nabble.com/PATCH-libtirpc-fix-compilation-error-td183319.html

At `freedom-u-sdk/buildroot`, apply patch:

```diff
diff --git a/package/libtirpc/0003-Add-rpcgen-program-from-nfs-utils-sources.patch b/package/libtirpc/0003-Add-rpcgen-program-from-nfs-utils-sources.patch
index 1cf861417c..f2b15fe2f1 100644
--- a/package/libtirpc/0003-Add-rpcgen-program-from-nfs-utils-sources.patch
+++ b/package/libtirpc/0003-Add-rpcgen-program-from-nfs-utils-sources.patch
@@ -83,7 +83,7 @@ index 0000000..2277b6f
 --- /dev/null
 +++ b/rpcgen/Makefile.am
 @@ -0,0 +1,22 @@
-+COMPILE = $(CC_FOR_BUILD) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
++COMPILE = $(CC_FOR_BUILD) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) -I../tirpc $(AM_CPPFLAGS) \
 +      $(CPPFLAGS_FOR_BUILD) $(AM_CFLAGS) $(CFLAGS_FOR_BUILD)
 +LINK = $(CC_FOR_BUILD) $(AM_CFLAGS) $(CFLAGS_FOR_BUILD) $(AM_LDFLAGS) $(LDFLAGS_FOR_BUILD) -o $@
 +
```

