---
layout: crate
crate: "swig4ada"
authors: ["Rod Kay",
"The SWIG developers"]
maintainers: ["Rod Kay <rodakay5@gmail.com>"]
licenses: ["GPL-3.0-or-later"]
websites: ["https://github.com/charlie5/swig4ada"]
tags: ["binding",
"generator",
"swig",
"c",
"cxx"]
version: "1.0.0"
short_description: "A fork of SWIG which generates Ada bindings to C and C++ libraries."
dependencies: [{crate: "cbound_gmp", version: "^1.0.0"},
{crate: "gnat", version: ">=12"},
{crate: "libgmp", version: "*"},
{crate: "libpcre2", version: "*"},
{crate: "swig4ada_support", version: "^1.0.0"}]
configuration_variables: []
configuration_values: []

---
SWIG 4.5.1 with a language module, '-ada', which generates a thin Ada binding to a library of C or of C++:

   $ swig4ada -ada [-c++] [-I<dir>] [-outdir <dir>] foo.i

writes a family of Ada specs and the wrapper file 'foo_wrap.c' (or 'foo_wrap.cxx'), which a program compiles
and links with the library. The specs need the packages of the crate 'swig4ada_support'.

The tool is built with the GMP and PCRE2 libraries of the system, and with the binding to GMP of the crate
'cbound_gmp', which swig4ada itself generated.

The tool is 'swig4ada' and never 'swig'. 'alr install' installs it as '<prefix>/bin/swig4ada' and the library
of SWIG, the folder 'Lib' of the crate, as '<prefix>/share/swig/4.5.1'. The tool reads the library from where
it stands beside its own executable, installed ('../share/swig/4.5.1') or in the crate ('../Lib'), so it finds
it under any prefix; the folder which the variable SWIG_LIB names comes ahead of both. The crate sets no
SWIG_LIB, as a SWIG which is not this one reads that variable too.

The crate is for Linux: the tool has not been built on macOS, and is not ready for Windows (it would not find
its library there, and cBound's binding to GMP takes the integer types of C as Linux has them).


