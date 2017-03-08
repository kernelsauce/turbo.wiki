lua: error loading module 'nixio' from file './nixio.so':
	./nixio.so: undefined symbol: MD5_Final

This happens after a any kind of build and install of nixio, but there's a real simple fix for this.

In the nixio makefile, change this line:

$(LINK) $(SHLIB_FLAGS) `$(NIXIO_LDFLAGS)` -o src/$(NIXIO_SO) $(NIXIO_OBJ) $(NIXIO_LDFLAGS_POST)

To this:

$(LINK) $(SHLIB_FLAGS) -o src/$(NIXIO_SO) $(NIXIO_OBJ) `$(NIXIO_LDFLAGS)` $(NIXIO_LDFLAGS_POST)

In other words, move the linker flags to the end of the line.. (line 89 in the Makefile at the time of writing)


***


This change also solves other "undefined symbols" errors. For example, when crosscompiling for an ARM this can be seen:

lua: error loading module 'nixio' from file './nixio.so':
	./nixio.so: undefined symbol: crypt
