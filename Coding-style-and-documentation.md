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

### Interface documentation

Document the interface as

/** Brief description
*
* Longer multi-line text if needed.
*
*@param p1 Parameter one
*@param p2 Parameter two
*/

### Non-interface comments
For documenting stuff not part of the interface like private members etc, use c-syle comments //.