# Producer-Consumer Problem in Go

Producer consumer is a concurrency pattern where producer goroutines generate items and consumer goroutines process them safely.

## How It Works
I used a buffered integer channel buffer := make(chan int, bufferSize) to act as a queue, eliminating the need for manual
mutex locks. In producer, each goroutine generates unique items after a random sleep and sends them via
buffer <- item, which automatically blocks if the channel hits its capacity
of 5 until space opens up. In consumer, each goroutine uses for item := range buffer to continuously 
pull and process items as they arrive.
To handle shutdown cleanly, I separated synchronization into two sync.WaitGroup
instances prodWg and consWg: main() waits on prodWg.Wait() until all producers
finish, calls close(buffer) to signal that no more items will be sent, and then waits on consWg.Wait()
while the consumers drain any remaining items from the channel.

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* Downey, A. B., The Little Book of Semaphores (Chapter 4.1: Producer-Consumer), Green Tea Press, https://greenteapress.com/semaphores/LittleBookOfSemaphores.pdf 01/12/2026.
* Go Authors, Effective Go Channels, Go Documentation, https://go.dev/doc/effective_go#channels 02/12/2026.
* Go Authors, The Go Programming Language Specification — Close*, Go Documentation, https://go.dev/ref/spec#Close 02/12/2026.
* Go Authors, A Tour of Go Range and Close, Go Documentation, https://go.dev/tour/concurrency/4 02/12/2026.
* Go Authors, sync package type WaitGroup, Go Documentation, https://pkg.go.dev/sync#WaitGroup 03/12/2026.