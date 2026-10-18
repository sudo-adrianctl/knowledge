## sync.WaitGroup

It lets you wait for group of gorotine to finish.
```go
// A WaitGroup waits for a collection of goroutines to finish. 
// The main goroutine calls Add to set the number of goroutines to wait for. 
// Then each of the goroutines runs and calls Done when finished. At the same 
// time, Wait can be used to block until all goroutines have finished. 
// 
// A WaitGroup must not be copied after first use. 
type WaitGroup struct { 
	noCopy noCopy // Used by vet tool to check for copying 
	// 64-bit value: high 32 bits are counter, low 32 bits are waiter count. 
	// access atomically, holds the state plus waiter count. 
	state atomic.Uint64 // Semaphore for waiters to sleep on. 
	sema uint32 
}
```

nocopy : 
	It's not data, it's trick for if you try to copy it after first use the Go '[[knowledge/golang/Tools#vet|vet]]' tool will warn you.
state: 
	 It packs goroutine counter ( how many `Done()` calls are still needed ) and waiter counter (how many gorotine are blocked on `Wait()`) both into the 64-bit integer. 
	 This [[#Atomic|atomic]] variable allows multiple goroutines to update and read the state safely and efficiently without needing locks 
sema:
	It's a semaphore used internally by the Go runtime. When a goroutine calls `Wait()` and the counter isn't zero, it essentially tells the runtime, "Okay, put me to sleep on this semaphore (`runtime_SemacquireWaitGroup`)." When the counter _does_ hit zero (because the last `Done()` was called), the runtime is signaled to wake up _all_ the goroutines sleeping on that semaphore (`runtime_Semrelease`). This `sema` field is key to understanding potential issues, as we'll see later.

common mistake
	1. Deadlock due to improper counter management
		If you call `wg.Done()` only at the end of a goroutine, it might not be executed if the goroutine returns early or encounters a panic, potentially causing a deadlock. Using `defer wg.Done()` ensures that it is called when the goroutine returns, even if it returns early.
	2. Improper context cancellation when using WaitGroup
		If the HTTP call blocks, `wg.Done()` never runs, and `wg.Wait()` blocks forever. Back to deadlock city!




## errgroup.Group
It simplifies error handling and coordinated cancellation across multiple goroutines.
``` go
package main
import (
	"context"
	"errors"
	"fmt"
	"net/http" // Assuming we might use this context for real calls
	"time"
	// Import the errgroup package
	"golang.org/x/sync/errgroup"
)
// Product model remains the same
type Product struct {
	ID int
	Availability string
	Price float64
	// Use pointers or sync.Mutex for concurrent writes if needed,
	// but simple fields are okay for this demo if reads happen after Wait().
}

// Simulate fetching availability
func fetchAvailability(ctx context.Context, product *Product) error {
// Simulate network call that respects context
	select {
		case <-time.After(100 * time.Millisecond):
			fmt.Println("Fetching availability for product 1...")
			product.Availability = "In Stock"
			fmt.Println("Availability fetched.")
			return nil
		case <-ctx.Done():
			fmt.Println("Availability fetch cancelled:", ctx.Err())
			return ctx.Err() // Propagate context error
	}
}

// Simulate fetching price - this one will fail
func fetchPrice(ctx context.Context, product *Product) error {
// Simulate network call that respects context but returns an error
	select {
		case <-time.After(50 * time.Millisecond): // Faster, but will error
			fmt.Println("Fetching price for product 1...")
			fmt.Println("Price fetch failed!")
			return errors.New("simulated network error fetching price")
		case <-ctx.Done():
			fmt.Println("Price fetch cancelled:", ctx.Err())
			return ctx.Err()
	}
}

func main() {
	product := &Product{ID: 1}
	// Create an errgroup.Group together with a cancellable context.
	// If any function run by eg.Go returns an error, eg.Wait() will return that error,
	// AND the context 'ctx' will be cancelled.
	eg, ctx := errgroup.WithContext(context.Background())
	// Goroutine to fetch availability
	eg.Go(func() error {
		// Pass the derived context 'ctx' down.
		// The function itself handles context cancellation.
		return fetchAvailability(ctx, product)
		// No wg.Add or wg.Done needed! errgroup handles the counting.
	})
	// Goroutine to fetch price
	eg.Go(func() error {
		// Pass the derived context 'ctx' down.
		return fetchPrice(ctx, product)
	})
	// Wait for both goroutines to complete.
	fmt.Println("Router is waiting for subgraph responses...")
	// eg.Wait() blocks until all goroutines launched by eg.Go have returned.
	// It returns the first non-nil error encountered, or nil if all succeed.
	// Importantly, if one eg.Go function returns an error, the 'ctx' derived
	// from errgroup.WithContext is cancelled, signaling other running goroutines
	// (that respect the context) to stop early.
	err := eg.Wait()
	// Check the error returned by Wait()
	if err != nil {
		fmt.Println("Error occurred during fetch:", err)
	// Because fetchPrice failed, ctx was cancelled. Depending on timing,
	// fetchAvailability might have printed "Availability fetch cancelled".
	// The product data might be incomplete.
	} else {
	// Only print the full product if everything succeeded.
		fmt.Printf("Successfully fetched data for Product ID %d: %+v\n", product.ID, *product)
	}
}
```


# Atomic
Atomic operations allow safe concurrency access to shared resource without locking mechanisms like mutexes.
It operating directly at the hardware level using CPU instructions like [[CAS (Compare-and-Swap)#What is Compare-and-Swap?|CAS]]
(compare and swap). 
This makes them particularly useful for:
- High-throughput counters and flags
- Lock-free queues and freelists
- Low-latency paths where locks are too expensive
### Common Atomic Operations
- `atomic.AddInt64`, `atomic.AddUint32`, etc.: **Adds values atomically.**
- `atomic.LoadInt64`, `atomic.LoadPointer`: **Reads values atomically.**
- `atomic.StoreInt64`, `atomic.StorePointer`: **Writes values atomically.**
- `atomic.CompareAndSwapInt64`: **Conditionally updates a value atomically.**
### Benchmarking Imapct
``` go
func BenchmarkAtomicIncrement(b *testing.B) {
    var counter int64
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            atomic.AddInt64(&counter, 1)
        }
    })
}

func BenchmarkMutexIncrement(b *testing.B) {
    var (
        counter int64
        mu      sync.Mutex
    )
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            mu.Lock()
            counter++
            mu.Unlock()
        }
    })
}
```

```bash
$go test -bench=. -count=5 -benchtime=3s
	goos: linux
	goarch: amd64
	pkg: atomic-bench
	cpu: 13th Gen Intel(R) Core(TM) i7-13700K
```

Avarage result

| Benchmark                   | Iteration   | Time per op (ns/op) |
| --------------------------- | ----------- | ------------------- |
| BenchmarkAtomicIncrement-24 | 369,721,015 | 9.743               |
| BenchmarkMutexIncrement-24  | 62844513    | 63.78               |


## Sync.Once
 
## Sync.Pool