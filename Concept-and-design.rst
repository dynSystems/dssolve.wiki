==================
Concept and design
==================
`dssolve <https://github.com/dynSystems/dssolve>`_ is a *kernel* written in modern C++. it provides functionality required to model and analyze dynamic systems based on ordinary differential equations. This page explains the hows and whys of the `dssolve' <https://github.com/dynSystems/dssolve>`_ design.


*******
Concept
*******
`dssolve <https://github.com/dynSystems/dssolve>`_ is a *kernel*. This means

* it runs as a separate process

* it provides an event loop

* it is interfaced with a message passing system

This has the following advantages

* Great freedom for the `User Interface`_

* Remote machines can be controlled from a local desktop or laptop


User Interface
==============
`dssolve <https://github.com/dynSystems/dssolve>`_ itself has no user interface, but is designed to be easily accessible from different modeling environments, each providing its own user experience. Modeling environments planing to work with `dssolve <https://github.com/dynSystems/dssolve>`_ are

* `Data2Dynamics <http://www.data2dynamics.org>`_: a modeling environment tailored to parameter estimation in dynamical systems, which can be found on `github <https://github.com/Data2Dynamics/d2d>`_.

* `PESTO <https://github.com/ICB-DCM/PESTO>`_: a widely applicable and highly customizable toolbox for parameter estimation in MATLAB.

* `dmod <https://github.com/dkaschek/dMod>`_: Dynamic modeling and parameter estimation in R.

Since the communication with `dssolve <https://github.com/dynSystems/dssolve>`_ is message based, an environment in want to work with `dssolve <https://github.com/dynSystems/dssolve>`_ simply needs to implement the message passing interface.


Message passing system
======================
Since the kernel and the modeling environment run as two independent processes possibly on different machines, they need a way to communicate. This communication is message based. Think of it as two processes sending e-mail to each other. The message passing system we use if `zeromq <http://zeromq.org/>` or zmq for short. zmq is data-type agnostic. Therefore, messages carry binary payload. `dssolve <https://github.com/dynSystems/dssolve>`_ provides an easy way to serialize arbitraty C++ types and classes.
