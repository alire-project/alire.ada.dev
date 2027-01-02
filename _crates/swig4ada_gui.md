---
layout: crate
crate: "swig4ada_gui"
authors: ["Rod Kay"]
maintainers: ["Rod Kay <rodakay5@gmail.com>"]
licenses: ["MIT"]
websites: ["https://github.com/charlie5/swig4ada-gui"]
tags: ["binding",
"swig",
"gui",
"gtk",
"editor"]
version: "1.0.0"
short_description: "A GUI to draft, edit and check the interface files of swig4ada."
dependencies: [{crate: "gnat", version: "^15"},
{crate: "gtkada", version: ">=26"}]
configuration_variables: []
configuration_values: []

---
An editor of the interface files ('.i') of swig4ada, a fork of SWIG 4.5.1 whose module '-ada' generates Ada
bindings to libraries of C and of C++. It drafts an interface file from the headers of a library, or of a package
of pkg-config, runs swig4ada on it, compiles the binding which it writes and links it with the library, and makes
the fixes of the messages which can not be wrong, round after round, until the binding builds. It then writes a
project which builds the binding, for a program to 'with'.

   $ alr run [-- foo.i]

The window is of GtkAda (GTK 3). The GUI runs, as it needs them, the 'swig4ada' of the PATH (not upstream SWIG,
which has no '-ada'), gcc, g++, gprbuild and pkg-config, and the pretty printers of the system where it has them
('gnatpp', 'clang-format'). It asks once for the folder of swig4ada's support packages, which every binding needs;
but run by 'alr exec' within a crate which depends on the crate 'swig4ada_support', it takes that crate's, and the
project which it writes of a binding 'with's that crate's project.

'documents/users_guide.md' is the guide to the window. The tests are not of the crate: they need Ahven, which the
index has not, and are built with gprbuild ('applet/test/suite').

The crate is for Linux, as the GUI reads the folders of its headers and libraries as Linux has them.


