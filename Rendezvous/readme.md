# Rendezvous in Go

A rendezvous is a meeting point where two goroutines wait for each other before either continues.

## How It Works
I set threadCount := 2, and I created an unbuffered channel
barrier := make(chan bool) alongside a sync.WaitGroup to ensure the main thread waits for
both routines to finish. After printing "Part A", the routines meet using if Num%2
!= 0 { barrier <- true } else { <-barrier }. Splitting the routines by parity assigns one as the sender and the
other as the receiver. Because the channel is unbuffered, whichever goroutine arrives first blocks until 
the second arrives to complete the handshake, guaranteeing both finish 
"Part A" before either prints "Part B".

## How to Run
To run any file within this repository, first download the C00297672CiaranOTooleCCDevLabs.zip. Next exctract the folder and open it up in GoLand. In doing so you will see each lab is in its own folder where you can run their respective main.go files.

## References
* McGranaghan, M. & Bendersky, E., Channel Synchronization, Go by Example, https://gobyexample.com/channel-synchronization 02/10/2026.