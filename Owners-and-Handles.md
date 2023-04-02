## Introduction

An important concept in the library is the notion of owners and handles.
Essentially, some types come in two flavors, that differ in their ownership semantics.
For instance, when working with a `window` instance, you don't have to worry about freeing the underlying `SDL_Window`, since that is automatically done when the `window` instance goes out of scope.
On the other hand, a `window_handle` will do nothing with the associated `SDL_Window` when it goes out of scope, since it does not assume ownership of the associated window.

You can always create handles from owners, but you can't create owners from handles.

## Terminology

* **Owner**: A class with owning semantics, i.e. it automatically manages the lifetime of the associated resources.
* **Handle**: A class with non-owning semantics, i.e. it performs no resource management at all.

## Syntax

In most cases, you'd want to use the owning versions of the library types.
As a result, owners have nicer and shorter names, e.g. `window` is the owning version of `basic_window`.
Handle types always feature a `_handle` suffix.
The handle version of `basic_window` is subsequently called `window_handle`.

## Rationale


