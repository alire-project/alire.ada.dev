---
layout: crate
crate: "swig4ada_support"
authors: ["Rod Kay"]
maintainers: ["Rod Kay <rodakay5@gmail.com>"]
licenses: ["ISC"]
websites: ["https://github.com/charlie5/swig4ada"]
tags: ["binding",
"c",
"cxx",
"swig"]
version: "1.0.0"
short_description: "Provides packages required by bindings produced by the 'swig4ada' tool."
dependencies: [{crate: "gnat", version: ">=12"}]
configuration_variables: []
configuration_values: []

---
The packages which the specs of a binding that swig4ada generates name in their context:

   - swig                : The types of C and C++ which 'interfaces.C' has not.
   - swig.Pointers       : Pointers to those types and to the types of C, and arrays of them.
   - swig.Guards         : A generic guard, which destructs an object of a C++ class when it leaves its scope.
   - swig.Exceptions     : Tells of the C++ exception which a wrapper has caught.
   - swig.std_Strings    : The C++ 'std::string'.
   - swig.wide_Strings   : Reads strings of wide characters, of C and of C++, as strings of Ada.
   - swig.string_Views   : Reads the characters of a C++ 'std::string_view' as a string of Ada.
   - swig.cpp_Exceptions : Gives the handler of an exception of C++ what was thrown.

'swig.Exceptions' and 'swig.std_Strings' import functions which a wrapper file of swig4ada defines, so a program
which uses either is linked with such a wrapper.

'swig.cpp_Exceptions', which a binding that is generated with '-cpp-exceptions' needs, is left out unless the
external 'Swig4ada_Support_Cpp_Exceptions' is "yes": it needs GNAT 15 or later, where the others need GNAT 12.


