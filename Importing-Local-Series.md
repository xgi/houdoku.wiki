**This page is a guide for how importing currently works; however, it is not definitive for how importing _should_ work. If you have suggestions, make a feature request.**

***

## FAQ

* What formats can I use to import?
  * You can either import a directory (see [Recommended Structure](#Recommended-Structure)) or an archive file (ZIP/RAR/CBR/CBZ). Archive files follow the same pattern for their internal directory structure. EPUB is not supported, sorry.
* Should I import as an archive or a regular directory?
  * Archives are a bit slower to read from, so if you're on a *very* low-end system you should use regular directories. Otherwise either option is fine.
* Does Houdoku make a copy of what I import?
  * No, Houdoku simply saves the location of the directory/archive you provide and reads from it when necessary. If you move the series on your filesystem, you will need to remove/re-add it in Houdoku (editing the path is a potential future feature).
* Can I update a series after I import it?
  * Yes, as long as the path to the directory/archive you provided on import remains the same, you can edit it as much as you like (add/remove pages, rename chapters, etc.). These are updated when you refresh the series just like they would be for an external series. However, you cannot currently edit the series metadata after the initial import.
* Do I need to import each series individually?
  * Yes, sorry.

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
