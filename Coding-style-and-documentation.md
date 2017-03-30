## Coding style
* Class declaration: CammelCaseWithLeadingCase
* Class instance: cammelCase

* Private member varibles: Prefix with m_
* Member whatever: cammelCase

* Getter: Just the name like double temperature(void)
* Setter: void setTemperature(double temperature)

* Filenames all lower case

* Run clang-format on your files to get spacing right. The clang-format configuration file is provided with the source code.


## Documentation of source code
Documentation of top-level objects, classes, enums etc. is done in the header file. Everything else is documented in the implementation file. We want to keep the headers as clutter-free as possible.

The public interface is documented with documented with doxygen. Private stuff can also be documented with doxygen, if you consider it important. For short comments, please use c-style //.