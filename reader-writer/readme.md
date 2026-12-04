# Readers-Writer in Go

Reader writer is a concurrency pattern allowing multiple readers to access shared data simultaneously while ensuring writers get exclusive access when modifying it.

## How It Works
I used a sync.Mutex to protect a shared reader counter *readers alongside a buffered channel 
roomEmpty := make(chan struct{}, 1) acting as a semaphore lock on the shared data. 
When a reader goroutine wants to read, it locks the mutex, increments *readerscounted++, and if it is
the first reader inside if *readers == 1, sends a signal into roomEmpty <- struct{}{} to block
any waiting writers from entering. Other readers can then enter and read *shared concurrently
without touching room. As each reader finishes, it decrements *readerscounted-- under the 
mutex lock, and the last one out if *readers == 0 drains <-room to unlock the room.
Meanwhile, each writer goroutine must send into room <- struct{}{} before modifying *shared, 
guaranteeing complete isolation until it finishes and releases <-room.

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* Downey, A. B., The Little Book of Semaphores (Chapter 4.2: Readers-Writers), Green Tea Press, https://greenteapress.com/semaphores/LittleBookOfSemaphores.pdf 03/12/2026.
* Go Authors, sync package type Mutex, Go Documentation, https://pkg.go.dev/sync#Mutex 04/12/2026.
* Go Authors, A Tour of Go Pointers, Go Documentation, https://go.dev/tour/moretypes/1 04/12/2026.
* Wikipedia Contributors, Readers–writers problem First readers–writers problem, Wikipedia, https://en.wikipedia.org/wiki/Readers%E2%80%93writers_problem 04/12/2026.