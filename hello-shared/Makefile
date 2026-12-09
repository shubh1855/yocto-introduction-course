CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc

.PHONY: all clean

all: hello libmessage.so

hello: main.o libmessage.so
	$(CC) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,libmessage.so -o $@ message.o

main.o: main.c message.h
	$(CC) -c -o $@ main.c

message.o: message.c message.h
	$(CC) -fPIC -c -o $@ message.c

clean:
	rm -f hello libmessage.so main.o message.o
