CC = $(CROSS_COMPILE)gcc

all: hello libmessage.so

main.o: main.c message.h
	$(CC) -c main.c -o main.o

message.o: message.c message.h
	$(CC) -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o hello

clean:
	rm -f hello libmessage.so main.o message.o

.PHONY: all clean

