# Libraries etc
## Graphics and event loop
* [sdl](http://www.libsdl.org/)
* [imgui](https://github.com/ocornut/imgui): Immediate Mode Graphical User interface

## Inter-process communication
### [zeromq](http://zeromq.org/)
* [Interfaces](http://zeromq.org/bindings:_start): C, C++, R()
* [Intro Gudio](http://zguide.zeromq.org/page:all)
* License LGPL, but we are allowed to [link to closed source](http://zeromq.org/area:faq#toc4)
* Large community
* Actively maintained
* Easiy API


### [nanomsg](http://nanomsg.org/index.html)
* [Interfaces](http://nanomsg.org/documentation.html): C, C++, R
* [Intro Gudio](http://tim.dysinger.net/posts/2013-09-16-getting-started-with-nanomsg.html)
* License: MIT
* Fairly small community
* Actively maintained


### Linear algebra library
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page)

### Testing
* [gtest](https://github.com/google/googletest): An [XUnit](https://en.wikipedia.org/wiki/XUnit) testing framework from Goggle.



## Computer algebra systems
### Kernel based
* [FriCAS](https://en.wikipedia.org/wiki/FriCAS)
* [Maxima](https://en.wikipedia.org/wiki/Maxima_(software))
* [giac/xcas](http://www-fourier.ujf-grenoble.fr/~parisse/giac.html)
* [Yacas](https://en.wikipedia.org/wiki/Yacas)

### API based
* [SymbolicC++](http://issc.uj.ac.za/symbolic/symbolic.html)
* [GiNaC](https://en.wikipedia.org/wiki/GiNaC)
* [giac/xcas](http://www-fourier.ujf-grenoble.fr/~parisse/giac.html)



## Conventions
* Class declaration: CammelCaseWithLeadingCase
* Class instance: cammelCase
* Member varibles: Prefix with m_
* Member whatever: cammelCase
* Getter: Just the name like double temperature(void)
* Setter: void setTemperature(double temperature)
* All lower case filenames
