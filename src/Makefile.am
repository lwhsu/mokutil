bin_PROGRAMS    = mokutil

mokutil_CFLAGS  = $(OPENSSL_CFLAGS)	\
		  $(EFIVAR_CFLAGS)	\
		  $(WARNINGFLAGS_C)	\
		  -DVERSION="\"$(VERSION)\""

mokutil_LDFLAGS = $(EFIVAR_RPATH_FLAGS)

mokutil_LDADD   = $(OPENSSL_LIBS)	\
		  $(EFIVAR_LIBS)	\
		  -lcrypt

if HAVE_LIBKEYUTILS
mokutil_CFLAGS  += $(LIBKEYUTILS_CFLAGS)
mokutil_LDADD   += $(LIBKEYUTILS_LIBS)
endif

mokutil_SOURCES = signature.h \
		  efi_hash.h \
		  efi_hash.c \
		  efi_x509.h \
		  efi_x509.c \
		  keyring.h \
		  keyring.c \
		  password-crypt.h \
		  password-crypt.c \
		  util.h \
		  util.c \
		  mokutil.h \
		  mokutil.c
