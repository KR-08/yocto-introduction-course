CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc

CFLAGS := -Wall -Wextra -O2
LDFLAGS := -L. -Wl,-rpath,'$$ORIGIN'
LDLIBS := -lmessage

.PHONY: all clean

all: hello libmessage.so

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,libmessage.so -o $@ $^

hello: main.o libmessage.so
	$(CC) $(LDFLAGS) -o $@ main.o $(LDLIBS)

main.o: main.c message.h
	$(CC) $(CFLAGS) -c -o $@ $<

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c -o $@ $<

clean:
	rm -f hello libmessage.so main.o message.o
