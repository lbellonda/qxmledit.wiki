#Metadata

## Introduction

The metadata records carry information about the data in which it is located without modify the data itself.
QXmlEdit supports descriptive metadata implementing it using an XML processing instruction whose target is  “qxmledit”.

## Metadata types
There are two types of metadata: updatable and static.

### Updatable Metadata
This kind of metadata carries information about the current state of the document and it can be automatically updated at each document modification if the relative option is enabled. The data that can be automatically updated consists of: document creation user and date and the document revision.

### Static metadata
The values contain semantic information and cannot be automatically updated without explicit user intervention. Some data are predefined, others can be inserted by the user when needed.

## Metadata implementation
The metadata live on the root level of the XML document. Each metadata record consists of a Processing Instruction composed by pseudo attributes. The first attribute is always “type”and denotes the metadata role.
The updatable metadata is composed by pseudo attributes that live all together in a single “info” type. Other metadata uses a single processing instruction having the attribute “value” for the real data.
No entities will be resolved in a metadata pseudo-attribute except the characters “double quote”, “single quote”, “greater than” and “minor than”, that are escaped using usual XML entities notation.

## Operation
### Creating a document
The updatable metadata record is inserted manually via menu command. The editable ones are inserted using a command that insert the updatables ones too.

### Reading a document
No metadata is automatically inserted on read.

### Saving a document
When saving, if the option is active, the updatable data are modified. If the metadata record does not exist in the XML document, it will not be inserted.
The only way to insert new metadata is via the menu command.
If only partial compiled metadata exists, QXmlEdit will complete it. Other unknown metadata information in the same processing instruction will be preserved for future compatibility. If no creation data exists, the data will be taken from the file data if available, else they will be created anew.

### Editing metadata
The metadata can be inserted in an XML document using a menu command or by using a dialog. The user defined metadata can be handled using the dialog user interface. Malformed data inserted by hand will be overwritten.


## Metadata summary
### Updatable Metadata
| *Name* | *Value* |
|--------|----------|
| creationUser |  The login name of the user |
| creationDate | The date of the creation |
| updateUser | The login name of the user |
| updateDate | The date of the modification |
| revision | A progressive value incremented at each writing operation|

### Static Metadata
The values have no special meaning respect to the user defined metadata, however they can be presented to the user in a configuration dialog.

Predefined data:

| *Name* | *Value* |
|--------|---------|
| project |  |
| name |  |
| copyright |  |
| domain | the scope at large of the file |
| version |  |
