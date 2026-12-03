# Dining Philosophers in Go

Dining Philosopher concurrency simulation where 5 philosophers share 5 forks.

## How It Works
I created a map of 5 buffered channels with a capacity of 1 forks[k] = make(chan bool, 1), allowing each channel
to act as an individual binary lock so only one philosopher can hold a fork at a time. Each philosopher goroutine runs through
5 cycles of thinking, acquiring forks, eating, and releasing forks. To break the symmetry that causes circular-wait deadlocks,
I used if index == 4 to reverse the pickup order for the final philosopher: Philosophers 0 through 3 grab their left fork before their
right fork, while Philosopher 4 grabs forks[rightFork] <- true first. Once finished eating,
each philosopher drains both channels <-forks[leftFork] and <-forks[rightFork] to put the forks back on the table for other
philosophers.

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* Go Authors, Go maps, The Go Programming Language Blog, https://go.dev/blog/maps 21/11/2026.
* Go Authors, A Tour of Go Functions, Go Documentation, https://go.dev/tour/basics/4 21/11/2026.
* Wikipedia, Dining philosophers problem, Wikipedia, https://en.wikipedia.org/wiki/Dining_philosophers_problem 21/11/2026.