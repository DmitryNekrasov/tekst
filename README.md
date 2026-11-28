# tekst

[![JetBrains team project](https://jb.gg/badges/team.svg)](https://confluence.jetbrains.com/display/ALL/JetBrains+on+GitHub)
[![Awesome Kotlin Badge](https://kotlin.link/awesome-kotlin.svg)](https://github.com/Heapy/awesome-kotlin)
[![GitHub license](https://img.shields.io/badge/license-Apache%202.0-green.svg?style=flat)](https://github.com/DmitryNekrasov/tekst/blob/main/LICENSE)
[![Kotlin](https://img.shields.io/badge/kotlin-2.4.20-blue.svg?logo=kotlin)](https://kotlinlang.org)
[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/dmitrynekrasov/tekst/build.yml)](https://github.com/DmitryNekrasov/tekst/actions/workflows/build.yml)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.dmitrynekrasov/tekst.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.dmitrynekrasov/tekst)
[![KDoc link](https://img.shields.io/badge/API_reference-KDoc-blue)](https://dmitrynekrasov.github.io/tekst/)

A Kotlin Multiplatform library for working with text by graphemes. A grapheme is what a user sees as one character, such as a letter with its accents, a flag, or an emoji with a skin tone. `String.length` counts UTF-16 chars, so 👋🏽 and 🇪🇸 count as 4 each, and `String.take` or `substring` can split them.

```kotlin
import tekst.nextGraphemeBoundary
import tekst.previousGraphemeBoundary

val text = "Hi 👋🏽 🇪🇸"
text.length                      // 12
text.previousGraphemeBoundary(7) // 3: Backspace after 👋🏽 deletes chars 3 to 6
text.nextGraphemeBoundary(8)     // 12: Delete before 🇪🇸 deletes the whole flag
```

The Kotlin standard library has no grapheme API. The platform APIs, like `BreakIterator` on the JVM and `Intl.Segmenter` in JavaScript, are not common code, and their results depend on the platform version. For example, `BreakIterator` before JDK 20 counts 👋🏽 and 🇪🇸 as 2 graphemes each. tekst has one implementation for all targets, with the rules of Unicode 18.0. Its `Utf8String` is a string of graphemes stored as UTF-8 bytes, more on that below.

Targets: JVM, JS, Wasm (JS and WASI), and Kotlin/Native for Linux, macOS arm64, Windows, iOS, watchOS, and tvOS.

tekst is a personal hobby and research project.

## Setup

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("io.github.dmitrynekrasov:tekst:0.3.0")
        }
    }
}
```

The library needs Kotlin 2.4.20 or newer. In a JVM or Android project, the same `implementation` line goes into `dependencies`.

## Graphemes in a String

`isGraphemeBoundary`, `nextGraphemeBoundary` and `previousGraphemeBoundary` take a char index of a `String`, a `StringBuilder` or another `CharSequence`, such as the buffer of an editor. They read the chars in place and allocate nothing. `startIndex` and `endIndex` limit a query to a part of the text, such as one line, and the query reads no char outside it.

A loop over the graphemes passes each boundary as `startIndex`, since the boundaries after a boundary do not depend on the text before it:

```kotlin
var start = 0
while (start < text.length) {
    val end = text.nextGraphemeBoundary(start, startIndex = start, endIndex = text.length)
    print("[${text.substring(start, end)}]") // [H][i][ ][👋🏽][ ][🇪🇸]
    start = end
}
```

Otherwise a call reads the grapheme around its index and the one before it, and in a run of flags also the run before it, since a boundary there depends on the number of flags before it. So a loop of such calls over a run of flags reads the run again for each flag, and its time grows as the square of the run length.

The graphemes are the extended grapheme clusters of [UAX #29](https://www.unicode.org/reports/tr29/). Their rules also keep a conjunct of an Indic script in one grapheme, so "नमस्ते" has 3: न, म and स्ते. The tests run the Unicode conformance file `GraphemeBreakTest.txt` and the CLDR tests of Indic words, and check that each RGI emoji sequence is one grapheme. They also compare the graphemes of random texts with a reference model, with ICU4J on the JVM and with `Intl.Segmenter` on Node.js.

## Utf8String

`Utf8String` is an immutable string of graphemes, stored as UTF-8 bytes. Its `length` counts graphemes, and `for` iterates over them. `.u8` encodes a `String` into a `Utf8String`, and `toString()` decodes it back.

```kotlin
import tekst.u8

val text = "Hi 👋🏽 🇪🇸".u8
text.length    // 6
text.byteCount // 20
text.take(4)   // Hi 👋🏽

for (grapheme in text) {
    print("[$grapheme]") // [H][i][ ][👋🏽][ ][🇪🇸]
}
```

`length` is computed on the first access and then kept. Like `String`, `Utf8String` is not an `Iterable`, and its `graphemes` property is a `Sequence<Grapheme>` that can be iterated more than once. A `Grapheme` equals another one with the same UTF-8 bytes. It reads the bytes of its string instead of copying them, so it can keep all of them in memory, and `toUtf8String()` copies only the grapheme. Iteration allocates nothing for an ASCII char or CR LF, which are shared objects, and one small object for any other grapheme.

A position in a `Utf8String` is a byte index, as in `copyInto`. Here the 3 boundary functions take a byte index, for example one from a hit test or a search, and `iterator(index)` starts at the grapheme that contains the byte. The iterator goes both ways. `previous()` returns the grapheme before it, and `skipNext()` and `skipPrevious()` move without a `Grapheme`. `take`, `drop`, `takeLast` and `dropLast` count graphemes, as `length` does.

```kotlin
text.isGraphemeBoundary(7)       // false: 👋🏽 takes bytes 3 to 10
text.previousGraphemeBoundary(7) // 3
text.takeLast(1)                 // 🇪🇸
```

`.u8` counts the UTF-8 length first, so it allocates only the result array. `toByteArray()` and `copyInto` give the bytes, and `toString()` decodes them again on each call. To cut the bytes at a grapheme boundary, for example to fit a text into a limit of bytes, take the index from an iterator:

```kotlin
val end = text.iterator(minOf(limit, text.byteCount)).index // the last boundary that fits
text.copyInto(buffer, endIndex = end)
```

There is no function that makes a `Utf8String` from bytes. `Utf8String` values are equal when their bytes are equal. An unpaired surrogate has no UTF-8 encoding, so it becomes U+FFFD (`EF BF BD`) on every platform. On the JVM, `String.encodeToByteArray()` writes `?` instead.

## Compile-time literals

With the utf8-string compiler plugin, `"...".u8` on a constant string is encoded during compilation, like `"..."u8` in C#. A constant string is a literal, a `const val`, a template or a `+` of them, and `trimIndent()` or `trimMargin()` on such a string.

Each literal is created once, in a private object of its file, and every evaluation returns the same `Utf8String`. Inside an inline function it is created on each evaluation instead, because the inlined code can end up in another file.

```kotlin
plugins {
    kotlin("multiplatform") version "2.4.20"
    id("io.github.dmitrynekrasov.utf8-string") version "0.3.0"
}
```

The compiler plugin API changes in every Kotlin release, so the plugin works only with Kotlin 2.4.20 and fails the build on other versions.

A receiver that is not a constant, for example `name.u8` or a template with a `Float`, `Double`, or unsigned value, is encoded at run time, and the plugin reports the `U8_NOT_CONSTANT` warning. `toUtf8String()` encodes a string at run time without the warning. An unpaired surrogate in a literal gives the `U8_UNPAIRED_SURROGATE` warning.

These warnings come from the compiler backend, so the IDE does not highlight them, and `@Suppress` works for them only on a declaration, like a function, a local variable, or a file, not on an expression. With `-Werror`, use such a `@Suppress("U8_NOT_CONSTANT")` or `-Xwarning-level=U8_NOT_CONSTANT:warning`. A warning in common code is repeated for every target, since the plugin reports from each platform compilation.

Without the plugin, `"...".u8` gives an equal `Utf8String`, created on each evaluation.

## Performance

The tables give the time to count the graphemes of a text of about 65,500 UTF-16 chars. `.u8.length` starts from a `String`, like the other implementations, so it encodes the string and then counts its graphemes. The number in parentheses is how many times `.u8.length` is faster than that implementation. Iteration over a `Utf8String` counts the graphemes of a string that is already encoded, with a `for` loop.

On the JVM, with JDK 25.0.5.1 and ICU4J 78.3, on an Apple M5:

| Text | `.u8.length`, us | Iteration over a `Utf8String`, us | ICU4J `BreakIterator`, us | `java.text.BreakIterator`, us |
| --- | ---: | ---: | ---: | ---: |
| ASCII | 15 | 33 | 561 (36x) | 444 (29x) |
| Cyrillic | 176 | 139 | 585 (3.3x) | 757 (4.3x) |
| CJK | 150 | 126 | 581 (3.9x) | 925 (6.2x) |
| Hangul | 201 | 158 | 576 (2.9x) | 843 (4.2x) |
| Emoji | 359 | 113 | 365 (1.0x) | 443 (1.2x) |
| Devanagari | 203 | 137 | 687 (3.4x) | 1425 (7.0x) |
| Combining marks | 269 | 170 | 253 (0.94x) | 369 (1.4x) |
| CR LF lines | 20 | 39 | 545 (28x) | 448 (23x) |

On Node.js 24.16.0, on an Apple M5 Max:

| Text | `.u8.length`, us | Iteration over a `Utf8String`, us | `Intl.Segmenter`, us |
| --- | ---: | ---: | ---: |
| ASCII | 174 | 104 | 2183 (13x) |
| Cyrillic | 441 | 425 | 2946 (6.7x) |
| CJK | 377 | 409 | 3374 (9.0x) |
| Hangul | 476 | 663 | 3175 (6.7x) |
| Emoji | 388 | 271 | 952 (2.5x) |
| Devanagari | 484 | 511 | 1956 (4.0x) |
| Combining marks | 458 | 303 | 862 (1.9x) |
| CR LF lines | 203 | 159 | 2087 (10x) |

The texts are random words in each script, emoji sequences, Latin letters with 1 to 8 combining marks, and ASCII lines with CR LF, from `Corpora.kt` in `tekst-benchmarks`. All the implementations give the same grapheme counts on them, although ICU4J and Node.js implement Unicode 17.0. For an ASCII text, `length` does not run the rules, since in ASCII every char except LF after CR is a grapheme. On the JVM, the graphemes in the `for` loop do not escape it, so the JIT can remove their allocation.

Each JVM number is the median of 5 forks, or of 10 forks for the iteration, and each Node.js number is the median of 3 runs. At about 100,000 runs of a benchmark the JIT compiles the loop of JMH together with the benchmark, and the time of tekst changes at that moment, by up to 2 times. So the warmup of a JVM fork is the time of 105,000 runs plus 10 s. In 2 cells the forks give one of two times: the iteration over combining marks takes 171 us in 7 forks of 10 and 107 us in the other 3, and `.u8.length` on emoji takes about 360 us in 4 forks of 5 and 183 us in the other one. `./gradlew :tekst-benchmarks:jvmComparisonBenchmark :tekst-benchmarks:jsComparisonBenchmark` runs the comparison once with a warmup of 5 s, which on the JVM ends before that moment for most of the texts.

On the same texts, a query at a random byte index, such as `nextGraphemeBoundary`, takes 1 to 19 ns on the JVM and 1 to 70 ns on Node.js, since it reads only the code points around the index. A walk back with `previous()` takes up to 4.6 times as long as the `for` loop on the JVM and up to 2.4 times on Node.js, because each step looks for the start of the code point before it and checks the pair of their classes. `./gradlew :tekst-benchmarks:jvmBoundariesBenchmark :tekst-benchmarks:jsBoundariesBenchmark` runs these benchmarks.

The bytes allocated by one count on the JVM, with JDK 25.0.5.1:

| Text | `.u8.length`, B | Iteration over a `Utf8String`, B | ICU4J `BreakIterator`, B | `java.text.BreakIterator`, B |
| --- | ---: | ---: | ---: | ---: |
| ASCII | 65,592 | 0 | 32 | 1,900,688 |
| Cyrillic | 121,016 | 0 | 32 | 1,900,672 |
| CJK | 196,704 | 0 | 32 | 1,900,896 |
| Hangul | 176,520 | 0 | 32 | 1,900,704 |
| Emoji | 130,056 | 0 | 32 | 558,472 |
| Devanagari | 176,240 | 0 | 32 | 1,140,624 |
| Combining marks | 117,520 | 0 | 32 | 387,080 |
| CR LF lines | 65,592 | 0 | 32 | 1,794,928 |

`.u8.length` allocates only the `Utf8String`, which is an array of the UTF-8 bytes of the text and an object of 32 B. The `for` loop allocates nothing, since the JIT removes the iterator as well as the graphemes. ICU4J allocates its 32 B in `setText`. The `setText` of `java.text.BreakIterator` finds all the boundaries of the text and keeps them in a list, which takes about 30 B for each grapheme.

A loop that keeps the graphemes, for example in a list, allocates 24 B for each of them except an ASCII char and CR LF. The boundary functions of a `String` and of a `Utf8String` allocate nothing on these texts. `./gradlew :tekst-benchmarks:jvmBenchmarkAllocations` reports these numbers for all the JVM benchmarks. A benchmark JVM also allocates about 7 KB per second outside the measured code, so the task prints up to 10 B more than the table.

## Development

`./gradlew generateUnicodeData` generates the grapheme tables and the test data from the Unicode 18.0 and CLDR 48 files in `unicode/`, and `./gradlew build` fails when the committed files differ from what it writes. A new Unicode version also needs the version constants in `tekst-generator/src/tekst/generator/Main.kt` changed and the rules reviewed. The JVM tests also check the generated tables against the Unicode files.

`./gradlew :tekst-benchmarks:benchmark` runs the benchmarks on the JVM, JS and Wasm JS, and on Kotlin/Native for macOS arm64 or Linux x64 when the host is one of them. `:tekst-benchmarks:jvmBenchmarkAllocations` reports the bytes allocated per operation on the JVM.

`./gradlew dokkaGenerate` writes the API reference to `docs/`. GitHub Pages serves it from the `docs/` of the gh-pages branch.

## License

Licensed under the [Apache License 2.0](LICENSE).

The grapheme tables and test data are derived from Unicode data files, Copyright © 1991-2026 Unicode, Inc., under the [Unicode License V3](unicode/license.txt).
