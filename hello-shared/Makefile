CC = ${CROSS_COMPILE}gcc
CFLAGS = -Wall -Wextra -g

# Target names
TARGET = hello
LIB = libmessage.so

# Default rule: builds both the shared library and the main executable
all: $(LIB) $(TARGET)

# 1. Compile message.c into Position-Independent Code (-fPIC) and create the shared library (-shared)
$(LIB): message.c message.h
	$(CC) $(CFLAGS) -fPIC -shared message.c -o $(LIB)

# 2. Compile main.c separately into an object file, then link it to libmessage.so
$(TARGET): main.o $(LIB)
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $(TARGET)

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Clean up build artifacts
clean:
	rm -f $(TARGET) $(LIB) main.o

.PHONY: all clean
