---
marp: true
title: Go Concurrency
author: Sébastien Boisgérault
theme: uncover
style: |
  pre, code {
    tab-size: 4;
    -moz-tab-size: 4;
  }
---

# Go Concurrency

🔄⏳🔀⏳🔄⏳🔀⏳🔄⏳🔀⏳🔄⏳🔀

---

## Goroutines 

💻 [A Tour of Go: Goroutines](https://go.dev/tour/concurrency/1)

```go
package main

import "time"

func say(s string) {
	for i := 0; i < 3; i++ {
		time.Sleep(100 * time.Millisecond)
		println(s)
	}
}
```

----

### Serial execution

🚀 Execute

```go
func main() {
	say("hello")
	say("world")
}
```

---

### Concurrent Execution

🚀 Execute

```go
func main() {
	go say("hello")
	say("world")
}
```

---

`go says("hello")`:

  - is a **non-blocking** call: it returns "immediately",
    and doesn't wait for the completion of the function.

  - its gets executed: 
  
      - **in the background**,

      - in its own **lightweight process**

      - with its own **execution thread**

  - **concurrently** with `say("world")`

---

### 🧪 Experiment

🚀 Run the same code several times.

What's going on?

---

![bg left:25%](images/tim-mossholder-QbHF_M47FeY-unsplash.jpg)

### ⚠️ Pitfall

  - 🎲 Concurrency $\to$ **non-determinism**

  - 🤔 Programs are harder to understand

  - 🪲 Beware the [Heisenbugs](Heisenbug)!

---

### 🩹 A Quick and Dirty Fix

Make sure that all messages are printed:

```go
func main() {
	go say("hello")
	say("world")
	time.Sleep(1 * time.Second)
}
```

--- 

### 🩹 A Proper Fix

WaitGroup 

```go
package main

import "sync"

func main() {
	wg := sync.WaitGroup{}
	wg.Add(1)
	go func() {
		say("hello")
		wg.Done()
	}()
	say("world")
	wg.Wait()
}
```

---

### Alternatively (DEPRECATED)... 

Use `WaitGroup` from the 🐚 [conc] library.

```go
package main

import "github.com/sourcegraph/conc"

func main() {
	wg := conc.WaitGroup{}
	wg.Go(func() {
		say("hello")
	})
	say("world")
	wg.Wait()
}
```

[conc]: https://github.com/sourcegraph/conc

---

### 📰 News!

This feature is now in the standard library!

```go
package main

import "sync"

func main() {
	wg := sync.WaitGroup{}
	wg.Go(func() {
		say("hello")
	})
	say("world")
	wg.Wait()
}
```

---
![bg right](images/uriel-soberanes-L1bAGEWYCtk-unsplash.jpg)

### ⚠️ Data races

```go
package main

import "time"

var counter = 0

func add(i int) {
	counter += i
}


func main() {
	for {
		println(counter)
		// 🔨 Hammer the counter!
		for i := 0; i < 1000; i++ {
			go add(1)
			go add(-1)
		}
		// 😴 Let the dust settle
		time.Sleep(time.Second) 
	}
}
```

---

### 🤦 Ooops

![bg contain](images/counter.svg)

---

## Shared Variables

  - In C/C++, you would use a 🔒 **lock** (mutex) to ensure that at most one process can access the `counter` variable at any given moment.

---

This also works in Go, but it's not idiomatic. Instead:

  > Don't communicate by sharing memory; 
  > share memory by communicating.

The core communication device is a **channel**.

---

![bg](images/christophe-dion-3KA1M16PuoE-unsplash.jpg)

## Channels

---

### Create

Channels are typed and (optionally) buffered:

```go
message := make(chan string, 1)

numbers := make(chan int, 10)

ready := make(chan bool) // same as make(chan bool, 0)
```

---

### Read & Write

```go
message <- "Hello world!"
s := <-message
println(s) // Hello world!
t := <-message // ⏳ blocked
```

```go
message <- "Hello"
message <- "world! // ⏳ blocked
```

---

```go
numbers <- 0
numbers <- 1
numbers <- 2
println(<-numbers)
println(<-numbers)
println(<-numbers)
println(<-numbers) // ⏳ blocked
```

---

Unbuffered channels seem useless at first sight

```go
ready <- true // ⏳ blocked
```

```go
status := <-ready // ⏳ blocked
```



---

... but they actually shine 

  - in a concurrent setting 
  
  - as a synchronisation mecanism!

----

### We're not ready yet

```go
package main

var ready = make(chan bool)

func Greetings() {
	for i:=0; i<10; i++ {
		println("Hello world!")
	}
	ready <- true
} 

func main() {
	println("begin")
	go Greetings()
	<-ready // Wait for the end!
	println("end")
}

```

---

### Parallel Computations

```go
package main

var c = make(chan int, 2)

func sum(s []int) {
	sum := 0
	for _, v := range s {
		sum += v
	}
	c <- sum
}

func main() {
	s := []int{7, 2, 8, -9, 4, 0}
	go sum(s[:len(s)/2])
	go sum(s[len(s)/2:])
	x, y := <-c, <-c
	println(x, y, x+y)
}
```

---

### Throttling Process

```go
package main

func throttled(input chan string) chan string {
	output := make(chan string)
	go func() {
		for {
			output <- <-input
			time.Sleep(3 * time.Second)
		}
	}()
	return output
}
```
-----

```go
package main

func main() {
	input := make(chan string, 10)
	output := throttled(input)
	for i:=0; i<10; i++ {
		input <- "Hello world!"
	}
	for i:=0; i<10; i++ {
		println(<-output)
}
```

---
### Sieve

```go
package main

func generate(ch chan int) {
	for i := 2; ; i++ {
		ch <- i
	}
}

func filter(in, out chan int, prime int) {
	for {
		i := <-in
		if i%prime != 0 {
			out <- i
		}
	}
}
```

---

```go
package main 

func main() {
	ch := make(chan int)
	go generate(ch)
	for {
		prime := <-ch
		println(prime)
		ch1 := make(chan int)
		go filter(ch, ch1, prime)
		ch = ch1
	}
}
```

---


### ✌️ No more data races

![bg left:33%](images/hello-i-m-nik-MAgPyHRO0AA-unsplash.jpg)

Channels: safe to use concurrently

```go
package main 

var counter = 0
var ch = make(chan int, 2000)

func add(i int) {
	ch <- i
}

func counterHandler() {
	for {
		counter += <-ch
	}
}
```

---

```go
package main

func main() {
	go counterHandler() // ⚡ New!
	for {
		// 🔨 Hammer the counter!
		for i := 0; i < 1000; i++ {
			go add(1)
			go add(-1)
		}
		time.Sleep(time.Second) // 😴
		println(counter) // 📈
	}
}
```

---

### Timers

Sequential implementation of two concurrent processes:

```go
for {
	for i:=0; i < 10; i++ {
		// Executed at ~10Hz
		println("FAST")
		time.Sleep(time.Second / 10) 
	}
	// Executed at ~1Hz
	println("SLOW") 
}
```

---

Consider instead

```go
func Printer(m string, d time.Duration) {
	for {
		println(m)
		time.Sleep(d)
	}
}

func main() {
	go Printer("FAST", time.Second / 10)
	Printer("SLOW", time.Second)
}
```

---

Even better

```go
func Printer(m string, d time.Duration) {
	for {
		wait := time.After(d)
		println(m)
		<-wait
	}
}

func main() {
	go Printer("FAST", time.Second / 10)
	Printer("SLOW", time.Second)
}
```

or use the [`time` module](https://pkg.go.dev/time)  `Ticker` & `Timer` API!

--- 

### Select

Wait on several channels at once:

```go
package main

import "time"

func main() {
	fast := time.Tick(time.Second / 10)
	slow := time.Tick(time.Second)
	stop := time.After(5 * time.Second)
	for {
		select {
		case <-fast:
			println("FAST")
		case <-slow:
			println("SLOW")
		case <-stop:
			println("STOP")
			return
		}
	}
}
```

---

![bg left:33%](images/tim-zankert-gm3M-CsuynI-unsplash.jpg)

```go
package main

import "time"

func HappyNewYear(year int) chan struct{} {
	trigger := make(chan struct{})
	newYear := time.Date(
		year, time.January,
		1, 0, 0, 0, 0, time.UTC)

	go func() {
		for {
			if time.Now().After(newYear) {
				trigger <- struct{}{}
				return
			}
			time.Sleep(time.Second)
		}
	}()

	return trigger
}

func main() {
	<-HappyNewYear(2027)
	println("🥳 Happy New Year!")
}
```


-----

# Appendices

-----

## NATS

Publish-subscribe communication with [NATS]

[NATS]: https://nats.io/

```go
package main

import (
	"fmt"

	"github.com/nats-io/nats.go"
)
```

---

```go

package main
func main() {
	nc, _ := nats.Connect("demo.nats.io") // NATS demo server
	defer nc.Close()
	defer nc.Flush()

	ch := make(chan *nats.Msg, 64)
	nc.ChanSubscribe("foo", ch)
	nc.Publish("foo", []byte("Hello from Go!"))
	msg := <-ch
	fmt.Printf("Received: subject=%q data=%q\n", msg.Subject, msg.Data)
}
```

----

## Ollama

A stateful chat with a local ollama model with the OpenAI API.
You need to make sure that 
- the Ollama server is installed and running and 
- you pulled the ministral-3:3b model beforehand.


```go

package main

import (
	"bufio"
	"context"
	"fmt"
	"os"
	"strings"

	"github.com/openai/openai-go/v3"
	"github.com/openai/openai-go/v3/option"
)

const (
	model  = "ministral-3:3b"
	ollama = "http://localhost:11434/v1"
)
```

-----

```go

package main

func main() {
	ai := openai.NewClient(option.WithBaseURL(ollama), option.WithAPIKey("unused"))
	ctx := context.Background()
	var messages []openai.ChatCompletionMessageParamUnion // the whole conversation, sent with every request
	input := bufio.NewScanner(os.Stdin)
	for {
		fmt.Print("> ")
		if !input.Scan() {
			break // EOF (ctrl+d) or read error
		}
		text := strings.TrimSpace(input.Text())
		if text == "" {
			continue
		}
		messages = append(messages, openai.UserMessage(text))
		response, _ := ai.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
			Model:    model,
			Messages: messages,
		})
		answer := response.Choices[0].Message.Content
		messages = append(messages, openai.AssistantMessage(answer))
		fmt.Printf("🤖 %s\n", answer)
	}
}

```