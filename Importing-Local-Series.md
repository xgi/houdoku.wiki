**This page is a guide for how importing currently works; however, it is not definitive for how importing _should_ work. See the [Planned Improvements](#Planned-Improvements).**

***

## How Importing Works

Houdoku treats every directory containing an image as a chapter. Therefore, it is _functional_ for any directory layout. The main concern is how metadata for chapters is parsed.

Things to keep in mind:

- Some releases separate a series only by volume. However, Houdoku will always list base directories as chapters.
- Currently, Houdoku only looks at base-level directory names. If you want metadata to be parsed, it needs to be included in the name of each of those directories.

Houdoku extracts the following from those directory names:

- It attempts to find a chapter number in the form `cXX`. This can have a decimal; e.g. `c201.4`. If a chapter number is not found, it attempts to find _any_ number (separated by spaces). Finally, it defaults to the previous chapter number + 1 (rounded down).
- It attempts to find a volume number in the form `vXX`. This can have a decimal. If the volume number is not found, it is omitted.
- It attempts to find a release group in the form `[Release Group]`. If not found, it is omitted.

## Recommended Structure

```
Manga Title
  - [Group] Manga Title v1
    - [Group] Manga Title v1 c1
      - 1.jpg
      - 2.jpg
      - [...]
    - [Group] Manga Title v1 c2
    - [Group] Manga Title v1 c3
  - [Group] Manga Title v2
    - [Group] Manga Title v2 c4
    - [Group] Manga Title v2 c5
```

## Planned Improvements

[placeholder]
