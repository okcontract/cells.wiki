## 0.2.0 (unreleased)

- Feature: Garbage collection
- Feature: GC utilities (`collector`, `reuseOrCreate`)
- Feature: More array utilities including filter, filterPredicateCell,
  find,
  findCell,
  findIndex,
  first,
  last,
  mapArray,
  mapArrayCell,
  reduce


## 0.1.7

- Fix: [Some computeFn were called more than once](https://github.com/okcontract/cells/issues/6)
- Fix: `_uncellify` did not properly check for custom classes 
- `sheet.newProxy()` is a shorthand for `new SheetProxy(sheet)`

## 0.1.6

- [`Debugger`](https://github.com/okcontract/cells/wiki/Debugger), a new utility class for interactive debugging
- `mapArray` accepts async functions

## 0.1.5

- Utilities to manipulate arrays: `mapArray`, `mapArrayCell`, `reduce`, `sort`, `filter`
- Remove deprecated `KeyValueStore`
- `_cellify` and `_uncellify` for tests (not exported at package level yet)
- Switch to [biome](https://github.com/biomejs/biome) for formatting and linting

## 0.1.4

- Manage rejections in `.set()` promises
- Reinstate overloaded type definitions for `.map()`