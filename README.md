# list

The slice operations Go's standard library leaves out: set algebra, positional extraction, sampling, reordering, sorting, zero stripping and substitution, as plain generic functions on `[]T`.

[![tests](https://github.com/bold-minds/list/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/list/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/472259665c5abe046eda290dff31c31d/raw/coverage.json)](https://github.com/bold-minds/list/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/list.svg)](https://pkg.go.dev/github.com/bold-minds/list)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why

The `slices` package sorts, searches and edits slices in place. It has no order-preserving dedup (`slices.Compact` only drops *consecutive* duplicates), no set algebra across several slices, no bounds-clamped ranges, no sampling. `list` adds those as 24 small functions. None of them mutates its input or panics on nil, empty or out-of-range input, and every slice result is a new, non-nil slice. It uses only the standard library.

## Install

```bash
go get github.com/bold-minds/list
```

Requires Go 1.23 or later.

## Quick start

```go
package main

import (
	"fmt"

	"github.com/bold-minds/list"
)

func main() {
	tags := []string{"go", "web", "api", "go", "web", "auth"}
	admins := []int{1, 2, 3, 4}
	editors := []int{3, 4, 5, 6}
	banned := []int{2, 5}

	fmt.Println(list.Unique(tags))                               // dedup, first occurrence wins
	fmt.Println(list.Union(admins, editors))                     // in any slice
	fmt.Println(list.Intersect(admins, editors))                 // in every slice
	fmt.Println(list.Minus(admins, editors))                     // in the first, not the second
	fmt.Println(list.Without(admins, 2, 4))                      // drop these values
	fmt.Println(list.Minus(list.Union(admins, editors), banned)) // compose

	s := []int{10, 20, 30, 40, 50}
	fmt.Println(list.FirstN(s, 2), list.DropL(s, 2)) // head, and the rest
	fmt.Println(list.LastN(s, 2), list.DropR(s, 2))  // tail, and the rest
	fmt.Println(list.Between(s, -10, 100))           // bounds clamped, no panic
	fmt.Println(list.At(s, -1))                      // negative index from the end
	fmt.Println(list.Sort([]int{3, 1, 2}), list.Compact([]string{"a", "", "b"}))
}
```

Output:

```
[go web api auth]
[1 2 3 4 5 6]
[3 4]
[1 2]
[1 3]
[1 3 4 6]
[10 20] [30 40 50]
[40 50] [10 20 30]
[10 20 30 40 50]
50 true
[1 2 3] [a b]
```

## API

Order is always defined: set operations keep the order of first occurrence, taking elements from the first slice before later ones.

### Set operations (`T comparable`)

| Function | Returns |
|---|---|
| `Unique[T comparable](s []T) []T` | `s` without duplicates, first occurrence kept. |
| `Union[T comparable](slices ...[]T) []T` | The unique elements of all the slices. |
| `Intersect[T comparable](slices ...[]T) []T` | The unique elements present in every slice, in the first slice's order. One slice: same as `Unique`. |
| `Minus[T comparable](a, b []T) []T` | The unique elements of `a` not in `b`. To subtract several slices: `Minus(a, Union(b, c))`. |
| `SymmetricDifference[T comparable](a, b []T) []T` | The unique elements in `a` or `b` but not both. |
| `Without[T comparable](s []T, items ...T) []T` | `s` with every occurrence of `items` removed. Does not dedup the rest. |

### Positional (`T any`)

Counts and indexes are clamped to the slice; a negative count gives an empty result.

| Function | Returns |
|---|---|
| `FirstN[T any](s []T, n int) []T` | The first `n` elements. |
| `LastN[T any](s []T, n int) []T` | The last `n` elements. |
| `DropL[T any](s []T, n int) []T` | `s` without its first `n` elements: the complement of `FirstN`. `n <= 0` gives a full copy. |
| `DropR[T any](s []T, n int) []T` | `s` without its last `n` elements: the complement of `LastN`. `n <= 0` gives a full copy. |
| `Between[T any](s []T, start, end int) []T` | `s[start:end]` with both bounds clamped; an inverted range gives `[]`. |
| `At[T any](s []T, i int) (T, bool)` | The element at `i`; negative `i` counts from the end (`-1` is the last). `false` if out of range. |
| `First[T any](s []T) (T, bool)` | `At(s, 0)`. |
| `Last[T any](s []T) (T, bool)` | `At(s, -1)`. |

### Sampling and reordering (`T any`)

Random choices use `math/rand/v2`'s top-level functions: safe for concurrent use, not for cryptography.

| Function | Returns |
|---|---|
| `Sample[T any](s []T) (T, bool)` | One random element; `false` if `s` is empty. |
| `SampleN[T any](s []T, n int) []T` | `n` distinct random elements (partial Fisher–Yates). `n >= len(s)` gives a shuffled copy. |
| `Shuffle[T any](s []T) []T` | A shuffled copy. |
| `Reverse[T any](s []T) []T` | A reversed copy. |

### Sorting

| Function | Returns |
|---|---|
| `Sort[T cmp.Ordered](s []T) []T` | A sorted copy, ascending. NaN sorts first. |
| `SortDesc[T cmp.Ordered](s []T) []T` | A sorted copy, descending. NaN sorts last. |
| `SortBy[T any](s []T, less func(a, b T) int) []T` | A copy sorted by `less`, which returns negative, zero or positive like `slices.SortFunc`'s comparator. |

### Zero stripping and substitution (`T comparable`)

| Function | Returns |
|---|---|
| `Compact[T comparable](s []T) []T` | `s` without the elements equal to `T`'s zero value (`""`, `0`, `false`, `nil`, ...). Not the same as `slices.Compact`, which drops consecutive duplicates. |
| `Replace[T comparable](s []T, old, newVal T) []T` | A copy with every `old` replaced by `newVal`. |
| `ReplaceFirst[T comparable](s []T, old, newVal T) []T` | A copy with the first `old` replaced by `newVal`. |

### Edge cases

- **NaN.** The set operations compare with `==` through a map, and `NaN != NaN`, so NaNs are never deduplicated or matched: `Unique([]float64{nan, nan})` keeps both and `Minus([]float64{nan, 1.0}, []float64{nan})` is `[NaN 1]`. Replace NaNs with a marker value first if you need them matched.
- **Non-comparable values in interfaces.** `comparable` is checked at compile time, but an `[]any` can hold a slice or map at run time. Comparing those panics, and `list` does not recover the panic.

## Benchmarks

Selected rows of `go test -bench . -benchmem -run '^$' -count 1` on an Intel Core Ultra 9 275HX, Go 1.26.0, linux/amd64. Inputs are small slices unless the name says `1K`; `bench_test.go` has the full set.

```
BenchmarkUnique_Small-24              	 3829046	       303.8 ns/op	     576 B/op	       8 allocs/op
BenchmarkUnique_WithDupes-24          	 4169578	       298.1 ns/op	     736 B/op	       7 allocs/op
BenchmarkUnique_1K-24                 	   51416	     24608 ns/op	   62152 B/op	      17 allocs/op
BenchmarkUnion_Two-24                 	 2593242	       447.1 ns/op	     864 B/op	       8 allocs/op
BenchmarkUnion_Three-24               	 2258876	       539.4 ns/op	    1120 B/op	       9 allocs/op
BenchmarkIntersect_Two-24             	 1545660	       768.2 ns/op	     784 B/op	       8 allocs/op
BenchmarkIntersect_Three-24           	 1389956	       847.0 ns/op	     784 B/op	       8 allocs/op
BenchmarkMinus_Basic-24               	 2655927	       464.7 ns/op	     736 B/op	       7 allocs/op
BenchmarkWithout_SingleItem-24        	18451431	        62.82 ns/op	      80 B/op	       1 allocs/op
BenchmarkWithout_MultipleItems-24     	11055248	       109.5 ns/op	      80 B/op	       1 allocs/op
```

The set operations allocate a map for membership plus the result slice; `Without` needs no dedup map, so it allocates once.

## Non-goals

- **No in-place variants.** Every function returns a new slice. Use `slices` when you want to mutate.
- **No index-based replace.** `s[i] = v` already does it.
- **No predicate operations** (find, filter, group by). See [`bold-minds/each`](https://github.com/bold-minds/each).

## Related

- Standard library [`slices`](https://pkg.go.dev/slices): sort, search, reverse, insert, delete and concat in place.
- [`bold-minds/each`](https://github.com/bold-minds/each): predicate and key-function operations on one slice (`Find`, `Filter`, `GroupBy`, `KeyBy`, `Partition`, `Count`, `Every`).
- [`bold-minds/kv`](https://github.com/bold-minds/kv): the same idea for typed maps.
- [`samber/lo`](https://github.com/samber/lo): a general-purpose utility library that includes `Uniq`, `Union`, `Intersect`, `Difference` and `Without` among many other helpers. `list` is the scoped version: set algebra plus positional, sampling, reordering, sorting, zero-stripping and substitution helpers, nothing else.

## License

MIT, see [LICENSE](LICENSE).
