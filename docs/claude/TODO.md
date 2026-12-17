# Folly of the Unbound — To-Do

Planned changes for this fork, in the owner's own words where possible. Nothing here is
started unless marked otherwise. Add new items at the bottom of the relevant section.

Legend: **[compiler]** = Roslyn change in this repo. **[library]** = lives in the .NET
runtime/BCL, not Roslyn — needs a different mechanism (see "Open questions").

## Ranges and indexing

- [ ] **Inclusive ranges on both ends** **[compiler]**. `[a..b]` includes index `a` *and*
      index `b`. `[0..0]` returns 1 element/char (index 0 only), not an empty result.
- [ ] **Reversed ranges** **[compiler]**. When the start is after the end (`[6..0]`), the
      range is evaluated right to left and yields the elements reversed, with no extra
      call needed.
- [ ] **`Substring` takes a start index and an end index, not a length** **[library]**.
      Presumably inclusive, to match the range rule above.
- [ ] **`.Length` on a range** **[compiler/library]**, reporting how many elements the
      range covers.

## `.Length` everywhere

- [ ] **Everything except `bool` gets a `.Length`** **[compiler/library]**.
  - Arrays, lists and other collections report their entry count.
  - Everything else reports its number of characters (i.e. the length of its string form).

## Directory naming (replace "folder" with "directory")

- [ ] **`SpecialFolder` becomes `SpecialDirectory`** **[library]**.
- [ ] **Every other use of the word "folder" becomes "directory"** **[library]**
      (e.g. `GetFolderPath`, `FolderBrowserDialog`, and any docs, messages and identifiers
      in this repo that say "folder").
- [ ] **`GetCurrentDirectory` becomes `GetCurrentDirectoryPath`** **[library]**.
- [ ] **New `GetCurrentDirectoryName`** **[library]**: returns only the name of the current
      directory (the last path segment), not the whole path.

## Parsing

- [ ] **`TryParse` accepts any type to any type** **[library/compiler]**. It tries to
      convert the value; on failure it returns `false`, on success it returns `true` plus
      the result.

## Stacks

- [ ] **Rename the stack operations** **[library]**:
  - `Peek` becomes `Current`
  - `Pop` becomes `GoUp`
  - `Push` becomes `GoDown`

## Open questions (to settle before starting)

1. **Library vs compiler.** This repo is Roslyn only. Items marked **[library]** (`Substring`,
   `SpecialFolder`, `GetCurrentDirectory`, stack methods, `TryParse`, `.Length`) are BCL APIs
   shipped by the .NET runtime, which this fork doesn't contain. Options: ship replacement
   types in a shim assembly the fork's compiler references, add compiler-side
   lowering or rewrites for the shapes it can see, or fork the runtime too.
2. **Breaking change to range semantics.** Making `[0..0]` one element changes the meaning of
   every existing `a..b` (today `[0..0]` is empty and the end is exclusive). That affects
   `Range`/`Index` lowering and slicing of `string`, arrays and `Span<T>`, plus the existing
   test suite.
3. **Reversed range on non-sequence receivers.** Does a reversed range work for `Span<T>`
   (which can't be reversed without copying)? And what does `[^1..0]` mean?
4. **Stack method names.** Written as "go up" / "go down" — `GoUp`/`GoDown` assumed. Confirm
   the casing and that `Current` is a method rather than a property.
5. **`.Length` on `bool`-excluded types.** Confirm the intended string form for numbers
   (`12345.Length` is 5?) and for user types without `ToString` overrides.
6. **Substring end index.** Inclusive (consistent with ranges) — confirm.
