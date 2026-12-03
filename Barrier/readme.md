# Barrier Synchronization in Go

A barrier is a checkpoint that pauses all goroutines until every one of them arrives before moving forward.

## How It Works
I combined a sync.Mutex with a buffered Go channel acting as a semaphore. 
After completing Part A, each goroutine calls mutex.Lock() and increments a 
shared counter via *count++ so multiple routines can safely track arrivals without causing 
race conditions. Once unlocked, each goroutine is blocked by <-sem which blocks execution immediately because 
the channel starts empty. When the final goroutine reaches the threshold 
if *count == *tot, it loops 10 times to send empty structs sem <- struct{}{} into the buffered 
channel, the channel unblocks every waiting routine simultaneously into Part B.

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* Go Authors, sync package type Mutex, Go Documentation, https://pkg.go.dev/sync#Mutex 01/10/2026.
* Go Authors, sync package type WaitGroup, Go Documentation, https://pkg.go.dev/sync#WaitGroup 01/10/2026.