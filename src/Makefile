.PHONY: all clean

all: tinylisp \
	tinylisp-extras-expand

tinylisp: tinylisp.c
	gcc -o tinylisp tinylisp.c

tinylisp-extras-expand: tinylisp-extras-expand.c
	gcc -o tinylisp-extras-expand tinylisp-extras-expand.c -lreadline

clean:
	rm tinylisp tinylisp-extras-expand
