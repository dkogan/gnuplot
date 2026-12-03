## Process this file with automake to produce Makefile.in -*-Makefile-*-
AUTOMAKE_OPTIONS = foreign

# empty
all:

##m4-files-begin
EXTRA_DIST = MacOSX Makefile.am.in buildvms.com config.cyg config.dj2 \
config.mgw config.nt config.os2 config.oww config.wc make_vms.com \
makefile.cyg makefile.g makefile.os2 makefile.vms makefile.wc \
watcom/Makefile djconfig.sh djgpp/config.h djgpp/Makefile watcom/config.h \
cygwin/Makefile mingw/Makefile msvc/Makefile woa/Makefile woa/copydlls.rex 
##m4-files-end

Makefile.am: Makefile.am.in
	rm -f $@ $@t
	sed -n '1,/^##m4-files-begin/p' Makefile.am.in > $@t
	echo EXTRA_DIST = MacOSX Makefile.am.in buildvms.com	\
	  config.* make_vms.com makefile.* watcom/Makefile	\
	  djconfig.sh djgpp/config.h djgpp/Makefile 		\
	  watcom/config.h cygwin/Makefile mingw/Makefile msvc/Makefile \
	  woa/Makefile woa/copydlls.rex \
	  | fmt \
          | (tr '\012' @; echo) \
	  | sed 's/@$$/%/;s/@/ \\@/g' \
          | tr @% '\012 ' >> $@t
	sed -n '/^##m4-files-end/,$$p' $< >> $@t
	chmod og-w $@t
	mv $@t $@

