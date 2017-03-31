[dssolve](https://github.com/dynSystems/dssolve) is a _kernel_ written in modern C++. it provides functionality required to model and analyze dynamic systems based on ordinary differential equations. This page explains the hows and whys of the [dssolve](https://github.com/dynSystems/dssolve) design.

# Concept
[dssolve](https://github.com/dynSystems/dssolve) is a _kernel_. This means

* it runs as a separate process

* it provides an event loop

* it is interfaced with a message passing system

This has the following advantages

* Great freedom for the [User Interface](user-interface)

* Remote machines can be controlled from a local desktop or laptop

## User Interface
[dssolve](https://github.com/dynSystems/dssolve) itself has no user interface, but is designed to be easily accessible from different modeling environments, each providing its own user experience. Modeling environments planing to work with [dssolve](https://github.com/dynSystems/dssolve) are

* [Data2Dynamics](http://www.data2dynamics.org>): a modeling environment tailored to parameter estimation in dynamical systems, which can be found on [github](https://github.com/Data2Dynamics/d2d).

* [PESTO](https://github.com/ICB-DCM/PESTO>): a widely applicable and highly customizable toolbox for parameter estimation in MATLAB.

* [dmod](https://github.com/dkaschek/dMod>): Dynamic modeling and parameter estimation in R.

Since the communication with [dssolve](https://github.com/dynSystems/dssolve) is message based, an environment in want to work with [dssolve](https://github.com/dynSystems/dssolve) simply needs to implement the message passing interface.


## Message passing system
Since the kernel and the modeling environment run as two independent processes possibly on different machines, they need a way to communicate. This communication is message based. Think of it as two processes sending e-mail to each other. The message passing system [dssolve](https://github.com/dynSystems/dssolve) uses is [zeromq](http://zeromq.org/) or zmq for short. zmq is data-type agnostic. Therefore, messages carry binary payload. [dssolve](https://github.com/dynSystems/dssolve) provides an easy way to serialize arbitrary C++ types and classes.


# Design

## Serialization and message passing
Serialization is implemented in the classes [Packer](packer) for creating an message and [Unpacker](unpacker) for extracting data from a message.

### Packer, implemented
Create a massage and hand it over to the message passing system

**Interface**
* `Packer::Packer()`

   Create an empty Packer object

* `void Packer::append(const std::vector<F>& payload)`

   Append a packet to the message stored in the Packer. The payload can be of any type `F`, as long as `F` is registered with the serialization system.

* `void Packer::dispatch(const Purpose& purpose)`

   Dispatch a message to the message passing system. Each message indicates in its envelope its purpose. This can help the receiving side to decide what to do with the massage.

* `std::vector<dss::byte> Packer::extract(const Purpose& purpose)`

   Extract the current message from the Packer.

* `void Packer::reset()`

   Remove all currently loaded packet from the Packer.

***

### Unpacker, implemented
Unpack packets from a message into std containers.

**Interface**
* `Unpacker::Unpacker()`

   Create an empty Unpacker object.

* `template<typename F> std::vector<F> Unpacker::get(std::size_t idx)`

   On packing, the type information of a packet is lost. Therefore, this get function needs to be informed about the data type it is about to extract. This is done by specifying its template parameter `F`. The type information is stored in the Unpacker on `load`ing a message.

* `void Unpacker::load (const std::vector<dss::byte>& message)`

   Load a message into the Unpacker and construct the table of content of the message.

## ODE setup and manipulation

### Equation, draft

### Model, draft

## Solutions of the system and sensitivities

### Solver, draft