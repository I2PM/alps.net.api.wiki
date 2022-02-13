# Extending the library with own classes

The library can easily be extended by own classes, which then can be filled with new functionality.
There are different scenarios for extending given classes of the library, and different ways to do it.

## Scenario 1: Standard in-memory modelling

This scenario is pretty simple, as the user only has to implement the given interface of a model component to write its own component.
Here, only parts of the model components might be implemented by new classes, or all of them.
Every standard implementation of a component the interacts with other component is implemented against the interface, so single implementations of components can be easily replaced.


## Scenario 2: Parse standard elements from an ontology to own/new implementations

As described in [Import](https://github.com/I2PM/alps.net.api/wiki/Import-Export-(Parsing)#import) under section import, a model might be imported from an ontology.
There are scenarios where a user might want that a standard model is parsed to special new classes containing additional functionality.

Example:
A model should be loaded and exported to Visio for visualization.
Therefor, every model element should also contain a corresponding VisioShape representing this model element.
All model elements should not be parsed to the standard library implementation, but to a new, self-defined Visio implementation.

<p align="center">
<img src="https://github.com/I2PM/alps.net.api/blob/main/ExtendVisioSubject.png" alt="Simple UML diagram for extending a standard implementation with own implementation"/>
</p>

### Solution 1: Changing the class factory of the parser

To understand this, it cannot hurt to take a look on how the ontology parser works.
Read more about in [Import: Understanding the parser](https://github.com/I2PM/alps.net.api/wiki/Import-Export-(Parsing)#additional-understanding-the-parser)

