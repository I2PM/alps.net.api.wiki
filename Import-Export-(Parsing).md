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