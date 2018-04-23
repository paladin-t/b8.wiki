The programming language of BASIC8 is quite unique, it's based on one of my other open source [project](https://github.com/paladin-t/my_basic), which is aimed to be an embeddable glue into other language. It's obviously different from other languages, yet one cannot create languages without foundation. In this page, I'll explain some differences between BASIC8 and some other programming languages, and ideas in common.

| | Classic BASIC | C | C# | BASIC8 |
|----|----|----|----|----|
| Phases | interpreting | compiling <br /> linking <br /> running | compiling to MSIL <br /> compiling to machine code <br /> running | parsing <br /> running |
| Typing | static, strong | static, weak | static, strong | dynamic, strong |
| Passing by | value | value, reference | value, reference | value, reference |
| Has pointer | no, but can `PEEK`&`POKE` | yes, you take all the risks | `unsafe`, MS is (mostly) in charge of not making you hurt yourself | I am in charge of not making you hurt yourself |
| Allocator | raw | `malloc`, `free` | managed by GC | managed by GC |
| Running | slow | fast | fast | slow |
| Development | limited by onscreen editor | limited by low-level abstraction | quick | quick |
| Dependency | the same BASIC computer to the development machine | no | .NET | [desktop player](https://steamcommunity.com/sharedfiles/filedetails/?id=1328785409) |

It's not difficult to tell that the code structure in the C language family is organized by `{ ... }`; the BASIC family uses more English less punctuation marks. But it's the surface. C memory is referenced/dereferenced by `&`/`*`, accessed by `->`/`.`, which brings fine grain, but requires more time in practice to manage. There are both value and referenced types in BASIC8, but you won't see that many different idioms on a same variable, instead, data types and valid operations are determined at runtime. This makes the major difference beneath that you think way different to solve different problem. All the purposes in C are for running fast and taking full control of hardware, that drives the designers of C have entitled this language to allocate memory precisely to bytes and accurately manipulate each allocated byte, but you have to know what's exactly going on in "memory" as a C programmer. The most important goal of a Fantasy Computer language is making quick prototyping and rapid development iteration, so it's more sensitive to compiling/parsing time, and helping you thinking higher-level to focus on creativity. It delays a part of the computing till runtime, which makes it not so fast comparing to C, but enforces to get one's ideas into shape. I programmed BASIC8 in C/C++ to encapsule compute-intensive tasks, and expose functions and libraries. I have to ensure there won't be memory leak, dangling pointer, over-bound accessing or whatever dangerous at the native side. You will still be prompted with an error of out of bound or something, don't forget computer only does what we tell it to, we have to be clear in mind about what we are up to. My role is to minimize your opportunity to worry about low-level matters.

It's also different from old-school BASIC. The functions in an old-school BASIC are more or less a sort of assembly aliases, which is fun, but I prefer making BASIC8 more productive.

Actually all programming languages are abstractions at some levels, and encapsule lower-level facilities. If you take a look at any hardware instruction set, assembly, old-school BASIC, C, C# (or MSIL per se), BASIC8, or LISP, Haskell, whatever, they look quite different from each other like monad cell, vegetables, your cat or dog, and yourself. But since all species on our planet are composed from a same set of fundamental elements; similarly programming is all about organize some data, and defining functionality and relation of them. Every species has its own purpose and energy to survive and evolve, even a simple paramecium can do something that a computer cannot. It is our mind behind a program, vitalizes it with spirit.

References:

* [Timeline of programming languages](https://en.wikipedia.org/wiki/Timeline_of_programming_languages)
* [SICP](https://mitpress.mit.edu/sites/default/files/sicp/index.html)
* [TAPL](https://www.cis.upenn.edu/~bcpierce/tapl/)
