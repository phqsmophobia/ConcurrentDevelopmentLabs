# Reusable Barrier in Go

A checkpoint that lets goroutines repeatedly sync up across multiple loops without overlapping.

## How It Works
Building on the code from the barrier lab, I wrapped the execution logic in a 5-iteration loop
for i := 1; i <= 5; i++ and introduced two buffered channels sem1 and sem2 to separate the 
arrival and reset phases so fast goroutines cannot out lap slower ones. In the first phase, each goroutine 
locks the mutex and increments *count++ until the 10th routine satisfies the if *count == *tot, filling 
sem1 to release all routines past <-sem1. The goroutines then decrement the counter *count-- under 
the mutex lock until the last routine hits if *count == 0, which fills sem2 and unblocks <-sem2 to 
reset the barrier for the next lap.

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* Go Authors, sync package type Mutex, Go Documentation, https://pkg.go.dev/sync#Mutex 01/10/2026.