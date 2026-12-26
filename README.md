Nettle crypto library for Unikraft
=============================

This is the port of Nettle crypto library for Unikraft as external library.
It works with musl; newlib is untested.
When adding the library in the dependencies list, the libraries should be like this:
`...$(UK_LIBS)/musl:$(UK_LIBS)/nettle:...`

Please refer to the `README.md` as well as the documentation in the `doc/`
subdirectory of the main unikraft repository.
