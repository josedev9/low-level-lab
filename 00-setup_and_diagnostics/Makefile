CC = gcc
CFLAGS = -g -Wall -Werror -Wpedantic -Wextra -fsanitize=address,undefined
TARGET = exercises/output.out
SRCS = $(wildcard exercises/*.c)
OBJS = $(SRCS:.c=.o)

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $(TARGET) $(OBJS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -rf $(OBJS) $(TARGET)
