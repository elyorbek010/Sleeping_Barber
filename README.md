# Sleeping Barber

The sleeping barber problem in C with POSIX threads.

One barber thread serves clients. A client who finds a free chair in the waiting room waits for the barber, a client who finds the room full leaves. The barber sleeps while the room is empty.

- `barbershop_open(chairs)` starts the barber with a waiting room of `chairs` seats.
- `have_a_haircut(id)` is called from each client thread. It returns `BARBERSHOP_SUCCESS` after the haircut or `BARBERSHOP_FULL` if there was no free chair.
- `barbershop_close()` stops the barber once the room is empty.

The waiting room is a bounded queue of client thread ids, protected by a `pthread_mutex_t`. The barber blocks on its condition variable while the queue is empty. When a haircut is done the barber wakes that client with `pthread_kill(id, SIGUSR1)`, and the client waits for it in `sigwait()`. `main.c` runs 15 clients against 5 chairs.

## Build and run

```sh
make
```

This builds `main` with AddressSanitizer and runs it.
