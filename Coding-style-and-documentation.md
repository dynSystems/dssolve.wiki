## Coding style
* Class declaration: CammelCaseWithLeadingCase
* Class instance: cammelCase

* Member varibles: Prefix with m_
* Member whatever: cammelCase

* Getter: Just the name like double temperature(void)
* Setter: void setTemperature(double temperature)

* Hanging braces
class widget
{
...
}
* Indentation: tabs, two spaces wide

* Filenames all lower case


## Documentation of source code
### Interface documentation: declatarions of classes and functions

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