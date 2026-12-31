# Hello, New World #1: Dither

Dec 31, 2026 · @John

Dither is a language for creative coding where one function can run on the CPU and also become a GPU shader. This is the first issue of the series, planned for Friday, January 8, 2027.

## The idea

In Dither you write a function once and choose how it runs: interpreted on Dither’s own virtual machine for quick changes, compiled to C or JavaScript for speed, or turned into a GPU fragment shader with a single `embed` line. For anyone drawing pixels, that means the code that paints the screen on the graphics card is ordinary Dither you can also call and test on the CPU. Vector and matrix math is part of the syntax, and types are inferred.

## Fact box

| Fact | Detail |
| --- | --- |
| Creator | Lingdong Huang, Future Sketches Group, MIT Media Lab |
| First public | Repository opened April 20, 2025; first tagged release, v0.0.1, August 11, 2025 |
| Latest release | v0.0.4, tagged October 5, 2026; latest code change December 29, 2026 |
| License | None stated: the repository has no license file, and GitHub lists none |
| Status | Under active development; the README says some parts don’t fully work yet |
| How it runs | Dither VM (interpreted), or compiled to C or JavaScript; functions compile to GLSL fragment shaders; Windows, macOS, Linux and the web |
| Try it | [Online editor](https://dither-lang.netlify.app/editor), nothing to install |
| Links | [Website](https://dither-lang.netlify.app) · [Tutorials](https://dither-doc.netlify.app/) · [Repository](https://github.com/LingDong-/dither-lang) |

## Code tour

Hello world needs one include, because even printing lives in the standard library.

```
include "std/io"

io.println("Hello, New World!");
```

Output:

```
Hello, New World!
```

The next program shows the main idea. `color` is a normal function. The program calls it on the CPU, then hands the same function to `embed`, which returns a complete GLSL shader as a string.

```
include "std/io"
include "std/math"
include "std/frag"
include "std/win"

// A helper and a pixel color, written as plain Dither functions.
func wave(x:f32):f32{
  return math.sin(x * 6.28) * 0.5 + 0.5
}
func color(@varying uv:vec[f32,2]):vec[f32,4]{
  return {wave(uv.x), uv.y, 0.5, 1.0}
}

// Call it on the CPU like any function.
io.println(color({0.25, 0.5}))

// Turn the same function into a GPU fragment shader.
src := embed color as "fragment"
io.println(src)

// Draw it.
frag.init(win.init(320, 240, win.CONTEXT_3D))
shader := frag.program(src)
while (1){
  frag.begin(shader)
  frag.render()
  frag.end()
  win.poll()
}
```

Output (the CPU result, then the generated shader):

```
{0.9999998211860657,0.5,0.5,1}
#version 120
varying vec2 v_uv;
float wave(float x){
return ((sin((x*float(6.28)))*float(0.5))+float(0.5));

}
vec4 color(vec2 uv){
return vec4(wave(uv.x),uv.y,float(0.5),float(1.0));

}
void main(){
gl_FragColor = color(v_uv);
if (gl_FragColor.a < 0.0) discard;
}
```

Three details stand out. The `@varying` hint marks `uv` as the per-pixel input, and the CPU compiler ignores it. Dither found the `wave` helper on its own and translated it into the shader too. The CPU answer is 0.9999998 rather than 1 because 6.28 is a little short of 2π.

## Same task every week: word frequency

Every issue runs the same job: read a text file and print its 10 most common words. The input is the Gettysburg Address as carved in the Lincoln Memorial (271 words). Letters are lowercased, anything that isn’t a letter splits words, and ties are listed alphabetically.

```
include "std/io"
include "std/str"
include "std/list"
include "std/dict"

// Read the file as raw bytes.
bytes := io.read_file("gettysburg.txt")

// Lowercase letters; turn everything else into a space.
for (i := 0; i < bytes.length(); i++){
  b := bytes[i]
  if (b >= 'A' && b <= 'Z'){
    bytes[i] = (b + 32) as u8
  }else if (b < 'a' || b > 'z'){
    bytes[i] = ' ' as u8
  }
}

// Count every word.
counts := dict[str,i32]{}
words := str.decode(bytes, "utf-8").split(" ")
for (i := 0; i < words.length(); i++){
  w := words[i]
  if (w.length() == 0) continue
  if (counts.has(w)){
    counts[w] = counts[w] + 1
  }else{
    counts[w] = 1
  }
}

// Strings can't be compared with <, so compare them letter by letter.
func before(a:str, b:str):i32{
  n := a.length()
  n <?= b.length()
  for (i := 0; i < n; i++){
    if (a[i] != b[i]) return a[i] < b[i]
  }
  return a.length() < b.length()
}

// Pick the 10 most common; ties go alphabetically.
ranked := counts.keys()
for (k := 0; k < 10 && k < ranked.length(); k++){
  best := k
  for (j := k + 1; j < ranked.length(); j++){
    a := ranked[j]
    b := ranked[best]
    if (counts[a] > counts[b] || (counts[a] == counts[b] && before(a, b))){
      best = j
    }
  }
  [ranked[k], ranked[best]] = [ranked[best], ranked[k]]
  io.println("%{counts[ranked[k]]} %{ranked[k]}")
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

Dither has no built-in lowercase or string comparison, so the program does both by hand. That gave a natural use for `<?=`, Dither’s “keep the smaller” operator, and the tuple swap on the second-to-last line.

## Hands-on notes

- **Install:** nothing, to try it. The online editor compiles in the browser and shows the intermediate code and the generated JavaScript beside the output. To run it on Linux, I built release v0.0.4 from source: the virtual machine and the four libraries these programs use compiled with gcc in seconds, and the compiler front end runs on Node.js.
- **Three ways to run it:** the word count printed the same top 10 on the Dither VM, compiled to C, and in the online editor, reading `gettysburg.txt` straight from disk on the first two. The VM run took 0.014 seconds.
- **What broke:** comparing two strings with `<`. The compiler refused it before running, with a clear message that pointed at the exact spot: `[typecheck error] '<' operator cannot be used on str at file "CURRENT" line 39 column 61`. Separately, v0.0.4’s JavaScript target stopped inside `before` with `TypeError: _$o_a.charCodeAt is not a function` under Node.js. The newer code in the repository (December 29) runs the same program correctly.
- **Gaps in the standard library:** the string library has no lowercase or compare function. The list library’s `sort` only takes a number to sort by. On the native build it uses C’s `qsort`, which doesn’t keep tied items in order, so ties can come out differently on the web and native. The word count ranks by hand to avoid that.
- **Files in the online editor:** `io.read_file` fetches a web address there, so to run the word count in the editor, swap the file name for a URL or a `data:` URL holding the text.
- **Docs:** the one-page syntax guide built into the editor covered everything these programs needed.

## Verdict

*For John to write: who should try it, and what to watch for next.*

## Draft notes for John (remove before publishing)

- Every output above is real. I ran all three programs in Dither’s official online editor on Dec 31, 2026, and ran hello world and the word count again with release v0.0.4 built in my cloud computer. The word count matched a separate check in Python.
- In the online editor the word count needed the text passed as a `data:` URL, because the editor can’t read a local file. The v0.0.4 runs read `gettysburg.txt` exactly as the code shows.
- I built v0.0.4 from its official repository at the v0.0.4 tag, not from the prebuilt download, because GitHub’s releases page wasn’t reachable from my cloud computer. I built only the virtual machine and the four libraries these programs need, so the shader sample wasn’t run there.
- The shader window stayed blank in my headless browser, though the CPU line and the shader text printed. It’s worth a look on your Mac.
- Hello world prints “Hello, New World!” to match the series name. That was my choice, not the plan’s.
- The input text is saved as gettysburg.txt in this project’s language-report folder, so every issue can use the same file. The three Dither programs are saved beside it.
- The missing license may be worth a line in your verdict.

## Sources

Checked Dec 31, 2026.

- [Dither website](https://dither-lang.netlify.app): creator, platforms, links
- [Dither repository README and SYNTAX.md](https://github.com/LingDong-/dither-lang): status, build targets, syntax; GitHub data for dates, tags and license
- [The Design of Dither](https://dither-doc.netlify.app/design): `embed`, types, collections
- [Dither online editor](https://dither-lang.netlify.app/editor): where every sample ran
- [Gettysburg Address, National Park Service](https://www.nps.gov/linc/learn/historyculture/gettysburgaddress.htm): the input text
