Nettle crypto library for Unikraft
=============================

This is the port of Nettle crypto library for Unikraft as external library.
It works with musl; newlib is untested.
When adding the library in the dependencies list, the libraries should be like this:
`...$(UK_LIBS)/musl:$(UK_LIBS)/nettle:...`

Public-key cryptography (libhogweed) is optional.
Enable it with `CONFIG_LIBNETTLE_HOGWEED`.

Only x86_64 and ARM64 are supported, because the elliptic curve tables are generated for 64-bit.

Please refer to the `README.md` as well as the documentation in the `doc/`
subdirectory of the main unikraft repository.
