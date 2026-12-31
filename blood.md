# Hello, New World #2: Blood

Dec 31, 2026 · @John

Blood is a new general-purpose language that compiles to native code and WebAssembly, and makes every function say which outside services it uses, so tests can swap them out. This is the second issue of the series, planned for Friday, January 15, 2027.

## The idea

In Blood, a function’s signature lists the services it touches, such as the file system or the clock, with `needs { ... }`, and the errors it can raise, with `fails { ... }`. A test then wraps the code in `provide { ... }` to hand it an in-memory file system, a fixed clock or a simulated disk that fails on cue, and the compiler wires those calls at compile time. The same library ships a model checker, `verify`, that tries every reachable state of a small model and shows the shortest path to a broken rule.

## Fact box

| Fact | Detail |
| --- | --- |
| Creator | Anomaly (the project’s own site credits the company, not named people) |
| First public | Repository created December 12, 2026 (seen on GitHub when the plan was written); v0.0.19, the first public pre-alpha release, tagged December 22, 2026 |
| Latest release | v0.0.28, tagged December 30, 2026; latest code change December 31, 2026 |
| License | MIT (LICENSE file, copyright 2026 Anomaly) |
| Status | Early pre-alpha, with no backward compatibility before 1.0; its own cryptography and TLS are unaudited |
| How it runs | Self-hosting compiler to native code and WebAssembly; macOS 15+ on Apple Silicon, Linux x86-64 and arm64 (glibc 2.27+, Clang 16+), Windows 10/11 experimental |
| Try it | Install script only; no online playground found |
| Links | [Website](https://blood-lang.org) · [Repository](https://github.com/anomalyco/blood) |

## Code tour

Hello world, adapted from the official starter `hello.blood`. Even printing is a service, so `main` lists `std.sys.Stdio` and passes on an I/O error with `?`.

```
namespace hello

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out("Hello, New World!\n")?
}
```

Output:

```
Hello, New World!
```

The next program shows the main idea, taken from the README. `page_size` reads a file, and the test gives it an in-memory file system so nothing touches the disk.

```
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

Output of `blood test`:

```
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

The `?? 25` gives a default when the file is missing or isn’t a number, so the same function works in production with the real disk and in the test with `MemFs`.

## Same task every week: word frequency

The same job as every issue: print the 10 most common words in the Gettysburg Address text file from issue #1. Letters are lowercased, anything that isn’t a letter splits words, and ties are listed alphabetically. This version follows the official `io.blood` and `top3.blood` starters (a `Map` to count, `sort_by` to rank).

```
namespace wordfreq

pub struct Entry { word: str, count: u64 }

/// Lowercase letters; turn every other character into a space.
pub fn clean(text: str) -> str {
    let out = ""
    for c in text.chars() {
        let l = std.text.lower_char(c)
        if l >= 'a' && l <= 'z' { out.push_char(l) } else { out.push(" ") }
    }
    out
}

pub fn count_words(text: str) -> Map<str, u64> {
    let m = Map.new()
    for w in text.split(" ") {
        if !w.is_empty() {
            let n = m.lookup(w) ?? 0
            m.insert_str_view(w, n + 1)
        }
    }
    m
}

pub fn top(m: Map<str, u64>, n: u64) -> str {
    let v: Vec<Entry> = []
    m.for_each { w, c => v.push(Entry { word: w.clone(), count: c }) }
    v.sort_by { a, b =>
        match b.count.cmp(a.count) {
            .Equal => a.word.cmp(b.word),
            o => o,
        }
    }
    let out = ""
    for i in 0..std.num.min(v.len(), n) {
        out.push("${v[i].count} ${v[i].word}\n")
    }
    out
}

pub fn main() -> u8 needs { std.sys.Fs, std.sys.Stdio } {
    try {
        let text = std.sys.Fs.read_text("gettysburg.txt")?
        std.sys.Stdio.write_out(top(count_words(clean(text)), 10))?
        0
    } catch {
        std.sys.IoError { .. } => 1,
        std.Malformed { .. } => 1,
    }
}
```

Output:

```
13 that
11 the
10 we
8 here
8 to
7 a
6 and
5 can
5 for
5 have
```

That’s the same top 10 as issue #1. In Blood, `chars()` hands out `std.text.Char` values, but arithmetic like `c + 32` and a literal like `' '` are plain numbers (`u32`), so `clean` lowercases with the standard library’s `std.text.lower_char` and adds the space as a one-letter string. The compiler also made `main` handle `std.Malformed` as well as an I/O error.

## Hands-on notes

- **Install:** the official command is `curl -fsSL https://blood-lang.org/install.sh | sh`, then adding `~/.blood/bin` to the path. Linux needs Clang 16+ and a Haswell-or-newer CPU (or `BLOOD_CPU=generic`). The script checks the release’s SHA-256 before unpacking it, and it installed 0.0.28 on Linux in a few seconds. `blood new hello` then makes a starter project with a test.
- **Speed:** `blood run` compiled and ran hello world in about a second. A release build of the word count took 0.6 seconds and made a 190 KB program that ran in 2 milliseconds.
- **WebAssembly:** hello world built for WASI (`--target wasm32-wasip1`) is 3,105 bytes, 1,629 gzipped, and printed correctly under Node.js. The word count wouldn’t link for WASI (`undefined symbol: open`). Blood’s targets page says as much: that target links no system calls yet, so there’s no file reading.
- **What broke:** the word count’s first draft failed to compile in two places. `c + 32` and `' '` are numbers, not characters (`expected std.text.Char, found u32`), and the `catch` in `main` missed a case (`this catch does not cover every case of std.Malformed`). Each fix was one line. The `Map`, `sort_by`, `for_each` and string templates compiled as first written.
- **Quality of errors:** every message named the rule, the line and column, and a fix. Leaving the `?` off in hello world gave `unhandled_failure`, with a hint to add `?`, a `try … catch` or a `?? fallback`. Changing the test’s file contents to `5O` failed it with `25 != 50` and printed the command to rerun only that test.
- **Docs:** strong for a pre-alpha. The repository has a guide with 17 topic cards (`blood guide <topic>` prints them offline), small starter programs and a “traps” card listing what Blood doesn’t have yet, such as `Map.iter()`.

## Verdict

*For John to write: who should try it, and what to watch for next.*

## Draft notes for John (remove before publishing)

- Every output above is real. I ran all three programs with Blood 0.0.28 on Linux x86-64 in my cloud computer on Dec 31, 2026. The word count matched issue #1 and a separate check in Python.
- blood-lang.org wasn’t reachable from my cloud computer, so I ran the same installer from Blood’s official repository (`tools/install/install.sh`). It downloaded release 0.0.28 from GitHub and checked its checksum. I couldn’t compare it with the copy blood-lang.org serves.
- I changed two parts of the word count to make it compile. In `clean`, `std.text.lower_char(c)` replaced `c + 32`, and `out.push(" ")` replaced `out.push_char(' ')`. In `main`, I added the `std.Malformed { .. } => 1` arm. The rest is as first drafted.
- Hello world and the README’s test ran exactly as drafted. The test has no `main`, so it runs with `blood test`.
- Release dates come from the repository’s tags: v0.0.19 on Dec 22 and v0.0.28 on Dec 30, 2026, ten releases in eight days. Notes for v0.0.29 are already in the repository, so the latest version may be newer by Jan 15.
- Hello world prints “Hello, New World!” to match issue #1; the official starter prints “hello, world”.
- The plan describes Blood’s idea as “typed effects”. Blood’s own docs call them services (`needs`) and failures (`fails`), so this draft uses Blood’s words.
- The plan noted a possible license question; Blood is clearly MIT.
- Blood isn’t taking outside pull requests, per its README. That may be worth a line in your verdict.
- The three programs are saved in this project’s language-report/blood folder, beside a Markdown and an HTML copy of this issue.

## Sources

Checked Dec 31, 2026.

- [Blood website](https://blood-lang.org): creator, install command, status, services and model checking
- [Blood repository](https://github.com/anomalyco/blood): README (status, platforms, examples), LICENSE, SECURITY.md, the starter examples in skills/blood/examples, docs/guide, pkg/verify, docs/targets.md, tools/install/install.sh and the release tags
- Blood changelog on blood-lang.org: release list
