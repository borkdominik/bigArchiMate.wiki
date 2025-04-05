# Current Issues

### Remove semantic highlighting of concept type keywords

Currently tokens representing an ElementType, JunctionType or Relation type as defined in terminals.langium get highlighted in the editor if they are used in ids or references. This behaviour is unintended and should be removed. The Langium docs describe the issue in more detail: https://langium.org/docs/recipes/keywords-as-identifiers/.


### Split tab functionality for form and diagram editor

Currently the functionality for splitting tabs up/down/right/left is only present in text based editor but not in the form and diagram editor. This feature should be implemented also for form and diagram editor.


### Improve UX for grouping and aggregation/composition relations

The current diagram editor lacks certain features like grouping or an improved UX for creating Aggregation/Composition relations. 


### Synchronization Improvements

Currently changes to and id and deletions of concepts to not automatically get synchronized in all their usages.
Also a “Delete from Model” diagram toolbar option in addition to the already existing “Delete from View” option would enhance UX in this regard.


### Improve Icon SVG of influence relation

The current implementation of the SVG icon does not exactly represent the definition in the ArchiMate specification.


### Flip aggregation/composition relation direction

When adding an aggregation or composition the direction currently is the wrong way around.


### Visual bug when editing the label of an element

When editing the label of an element it “jumps” to the right. This should be fixed.



### VS Code Extension

Currently only the language server can be deployed as a Visual Studio Code extension. To enable all other features currently available in bigArchiMate they would have to be re-implemented without the Theia dependencies.


### Error when packaging as an Electron app

When trying to package the app as an Electron app for deployment (yarn theia:electron package) currently an error occurs.