# odb

Is a Graph Database written in C++. Given that it's a RAM based database, it can be fast. To become faster, it indexes immediately anything it becomes aware of.

odb17 (the current model) uses C++ feature up to C++ 17. So you need a modern compiler.

The project depends on

* boost containers
* libjsoncpp
* non-boost asio
* liblinenoise

# Structure

* COdb
  * CThing (will become CNode)
  * CProperty (of things)
  * CReason (to link two things)
  * CAtom (data element for things)

# API documentation

[Read the docs](http://odb17.readthedocs.io)

# Future

The future will not be estimated but, we expect:  

* a conan package with static and dynamic library
* a Python API
* a HTML GUI (besides the possible Python GUIs)
