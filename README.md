# platforms: ISA Index

[![GitHub Pages](https://badgen.net/static/gh/Homepage?icon=github&color=purple)](https://mcandre.github.io/platforms/) [![License](https://badgen.net/static/license/BSD/ab2b29?icon=freebsd)](LICENSE.md) [![AI](https://badgen.net/static/ai/Gemini|assist?color=886fbf&icon=google-gemini)](AI-DECLARATION.md)

# ABOUT

Historically, the tech industry has not been great at standardizing the names of hardware chips.

So we built an index.

# EXAMPLES

## Random Sample

```console
% for i in {1..3}; do jq --argjson r "$(shuf -i 0-2147483647 -n 1)" '.[$r % length]' index.min.json; done
{
  "context": "Kali Linux",
  "authoritative_id": "armv7",
  "bitness": 32,
  "endianness": "LE",
  "port_tree": "armhf",
  "package": "armhf"
}
{
  "context": "LLVM",
  "authoritative_id": "loongarch64",
  "bitness": 64,
  "endianness": "LE",
  "port_tree": "loongarch64",
  "package": "loongarch64"
}
{
  "context": "Go",
  "authoritative_id": "chipset-independent",
  "package": "any"
}
```

## Search

```console
% jq 'map(select(.context | ascii_downcase | contains("dragonfly")))' index.min.json
[
  {
    "context": "DragonFly BSD",
    "authoritative_id": "chipset-independent",
    "package": "DragonFly:*"
  },
  {
    "context": "DragonFly BSD",
    "authoritative_id": "i686",
    "bitness": 32,
    "endianness": "LE",
    "port_tree": "i386",
    "package": "DragonFly:*:i386"
  },
  {
    "context": "DragonFly BSD",
    "authoritative_id": "x86-64",
    "bitness": 64,
    "endianness": "LE",
    "port_tree": "x86_64",
    "package": "DragonFly:*:x86_64"
  }
]
```

```console
% jq 'map(select(.bitness == 64) | select(.context | ascii_downcase | contains("rust"))) [:2]' index.min.json
[
  {
    "context": "Rust",
    "authoritative_id": "aarch64",
    "bitness": 64,
    "endianness": "LE",
    "port_tree": "aarch64",
    "package": "aarch64"
  },
  {
    "context": "Rust",
    "authoritative_id": "aarch64_be",
    "bitness": 64,
    "endianness": "BE",
    "port_tree": "aarch64_be",
    "package": "aarch64_be"
  }
]
```

## Recommended

* [bash](https://www.gnu.org/software/bash/)
* [jq](https://jqlang.org/)

# RESOURCES

Prior art, personal plugs, and tools for developing portable applications (including non-Rust projects)!

* [Docker](https://www.docker.com/) - container automation framework
* [UTM](https://getutm.app/) - macOS emulator
* [mcandre/chiri](https://github.com/mcandre/chiri) - cross-platform package generator
* [mcandre/crit](https://github.com/mcandre/crit) - Rust cross-compiler
* [mcandre/tuco](https://github.com/mcandre/tuco) - Go cross-compiler
* [qemu](https://www.qemu.org/) - softwre emulation framework
* [clang](https://clang.llvm.org/) - compiler for the hyperportable C programming language
* [Go](https://go.dev/) - Portable imperative programming language
* [Rust](https://rust-lang.org/) - Portable functional programming language
* [xgo](https://github.com/techknowlogick/xgo) - cGo cross-compiler

🏙️
