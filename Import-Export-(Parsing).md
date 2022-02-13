# Parsing

When it comes to parsing, the class `PASSReaderWriter` (Namespace `alps.net.api.parsing`) is a utility class that is able to import existing PASS process models from a given ontology (as file in owl/rdf format) as well as to export current in-memory models to a new owl/rdf-formatted file.

Because some methods are expensive but must be run once before parsing can begin, this class is modeled as singleton (The instance can be retrieved by calling `PASSReaderWriter.getInstance()`).

When importing or exporting, all filepaths can be passed as full or relative path.

## Import

The import behavior of the class is not static, but relies on the pre-loaded PASS and ALPS structure.
So to be able to import models from an ontology correctly, the Standard PASS and the abstract layered PASS files the models depend on must be loaded first.
To load these structure-defining files, the method
`loadOWLParsingStructure(IList<string> filepathsToOWLFiles)`
should be used.

If several models are loaded that depend on the same Standard PASS and/or ALPS file, this method must not be called again.
Because this method is very expensive, it is to be avoided to call the method if not especially needed.

The models then can be imported by calling
`IList<IPASSProcessModel> loadModels(IList<string> filepaths, bool overrideOWLParsingStructure = false)`
If the Standard PASS and/or ALPS file have not been loaded before, their locations can be passed here as well and overrideOWLParsingStructure can be set to true.

Assuming the file for defining the current Standard PASS exists in „C:/Documents/PASS/standard_PASS_ont_v_1.1.0.owl", the ALPS file in "C:/Documents/PASS/abstract-layered-pass-ont.owl", and the model that is to be loaded in  "C:/Documents/PASS/myModel.owl", the model can be loaded with the following code:

```
IPASSReaderWriter io = PASSReaderWriter.getInstance();

// Prepare the paths to the structure-defining owl files
IList<string> paths = new List<string>
{
    "C:/Documents/PASS/standard_PASS_ont_v_1.1.0.owl",
    "C:/Documents/PASS/abstract-layered-pass-ont.owl",
};
// Load these files once (no future calls neded)
io.loadOWLParsingStructure(paths);

IList<IPASSProcessModel> models = io.loadModels(new List<string> { "C:/Documents/PASS/myModel.owl" });
```

## Export

There are two ways of exporting a model to an owl file.
1. The method
`string exportModel(IPASSProcessModel model, string filepath, out IGraph exportGraph)`
provided by the `IPASSReaderWriter` interface is used.
The method returns the full path to the created file (if succeeded) and provides optionally the underlying triple graph that was used for the export (might be handy for debugging)
another method with only changed signature (no exportGraph) exists, in case the output `IGraph` is not needed.
2. The method
`string export(string filepath)`
can be called on the model directly. This provides no underlying triple graph, but yields the same result as using the method of the `IPASSReaderWriter` interface.


***

## Additional: Understanding the parser

More information can as well be gathered from the documentation found in the [interface of the parser](https://github.com/I2PM/alps.net.api/blob/main/alps%20.net%20api/alps.net.api/parsing/IPASSReaderWriter.cs).

### Loading structure-defining ontologies

Before a model can be parsed, the structure-defining ontologies that are used by the model have to be loaded.
These might be i.e. the latest version of the standard-pass-ont and the latest version of the alps-ont.
Once loaded, the parser creates two trees:
* An **ontology tree**, created from the loaded ontology file.
This tree contains the inheritance structure of the PASS Process Model Elements given by the ontology files.
* A **class tree**, created from all classes expending the `PASSProcessModelElement` class.
This tree contains the inheritance structure of the implementations of the PASS Process Model Elements given by the library.
Now the parser tries to map both created trees, starting int the ontology tree with the PASS Process Model Element, in the class tree with the `PASSProcessModelElement` class.

To check whether a C# class is a valid representation for an ontology class, the function  
`int canParse(string className);` inherited by [IParseablePASSProcessModelElement](https://github.com/I2PM/alps.net.api/blob/main/alps%20.net%20api/alps.net.api/parsing/IParseablePASSProcessModelElement.cs) is called with the string representing the ontology class.
If a ontology class and a C# class can be mapped, the string representation of the ontology class and an instance of the C# class are stored inside a dictionary.
Afterwards, the parser tries to map each child of the ontology class respectively with children of the C# class.
Special scenarios:
* There is no valid C# implementation for an ontology class:
This ontology class and all children are passed using the mapped C# class of the parent, assuming there is also no C# class that can parse one of the children.
* There are several C# classes that are valid representations for one ontology class:
All classes being a valid representation are stored in the dictionary.
This of course excludes more general classes, as all parent classes in C# will be valid representations as the parent classes are valid representations for one of the parent ontology classes.

<p align="center">
<img src="https://github.com/I2PM/alps.net.api/blob/main/ParserTreeExtension1.png" alt="Example image for multiple C# mappings to one Ontology class"/>
</p>

### Parsing an ontology model to instances

Once the dictionary is generated completely, models can be passed using its provided information.
For a each instance of an element in a model ontology, the parser asks a [PASSProcessModelElementFactory](https://github.com/I2PM/alps.net.api/blob/main/alps%20.net%20api/alps.net.api/parsing/IPASSProcessModelElementFactory.cs) to create a suitable C#-instance of this element. The method  
`string createInstance(Dictionary<string, List<(ITreeNode<IParseablePASSProcessModelElement>, int)>> parsingDict, List<string> names, out T element);`
receives the parsing dictionary containing Ontology class URIs as keys and a list of instances of C# classes that provide a valid representation as values.

It also receives a list of names the element has in the ontology file.
This is because ontology classes can inherit multiple times.
I.e. an element named myDoState123 can be of type DoState and AbstractState at the same time, so both these ontology classnames are passed in this list.

The factory chooses one name and returns a copy of a mapped C# instance.
