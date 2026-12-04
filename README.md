# MyDictionary

A hand-written generic key-value collection in C#, built from scratch to understand how `Dictionary<TKey, TValue>` works under the hood. The program runs the built-in .NET `Dictionary` and the custom `MyDictionary<T, V>` side by side.

## Overview

`MyDictionary<T, V>` stores keys and values in two parallel arrays. Every time an item is added, both arrays are replaced with copies that are one element larger.

| Member | Description |
| --- | --- |
| `Add(T key, V value)` | Grows both internal arrays by one and appends the new pair |
| `Count` | Returns the number of stored pairs |
| `List()` | Prints every key-value pair to the console |

## Example output

```text
2
[1, Adana]
[2, Ankara]
5
Key: 1 Value: Adana
Key: 2 Value: Ankara
Key: 13 Value: Bitlis
Key: 33 Value: Mersin
Key: 34 Value: İstanbul
```

The first three lines come from the built-in `Dictionary`, the rest from `MyDictionary`.

## Concepts demonstrated

- Generic classes with two type parameters
- Arrays and manual resizing
- Constructors and properties
- Comparing a custom implementation with the standard library

## Limitations

This project is educational and intentionally simple:

- Every `Add` copies both arrays, so adding items costs O(n)
- There is no key lookup, duplicate-key check or removal
- The built-in `Dictionary<TKey, TValue>` uses a hash table and should be used in real applications

## Tech stack

- C#
- .NET 6 (console application)

## Getting started

### Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) (the project targets `net6.0`; change `TargetFramework` in `MyDictionary.csproj` if you want to use a newer version)

### Run

```bash
git clone https://github.com/<your-username>/MyDictionary.git
cd MyDictionary
dotnet run --project MyDictionary
```

## Possible next steps

- Add key lookup (an indexer such as `dictionary[key]`)
- Reject duplicate keys
- Implement `Remove`
- Use a hash-based approach for faster lookups
