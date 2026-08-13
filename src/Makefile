.PHONY: all distclean

TARGETS=tinylisp \
	tinylisp-commented \
	tinylisp-extras \
	tinylisp-opt \
	tinylisp-float \
	tinylisp-float-extras \
	tinylisp-float-opt \
	tinylisp-extras-expand \
#	lisp850 \
#	lisp850-opt

all: $(TARGETS)

##############################################################################
tinylisp: tinylisp.c
	cc -o tinylisp tinylisp.c

tinylisp-commented: tinylisp-commented.c
	cc -o tinylisp-commented tinylisp-commented.c

tinylisp-extras: tinylisp-extras.c
	cc -o tinylisp-extras tinylisp-extras.c -lreadline

tinylisp-float-extras: tinylisp-float-extras.c
	cc -o tinylisp-float-extras tinylisp-float-extras.c -lreadline

tinylisp-extras-expand: tinylisp-extras-expand.c
	cc -o tinylisp-extras-expand tinylisp-extras-expand.c -lreadline

#lisp850:
#lisp850-opt:

##############################################################################
distclean:
	rm -rf $(TARGETS)
