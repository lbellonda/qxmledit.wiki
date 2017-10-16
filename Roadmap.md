The next thing is a reworking of the XSD reporting feature in paginated and non paginated formats (PDF and HTML) for better XSD documentation.
Two types of reports will be generated: simple and complete where the difference is the level of detail of referenced elements and types.

The diagram of the schema will consist of outline or logical view depending what is the current choice in the XSD display panel from whom the report is created.

Graphviz (www.graphviz.org) can be used to generate the diagram.

A sample of the current generated report is visible at the following links; the included XSD diagram is independent of the report type:

* [simple report in PDF format for Apache FOP’s intermediate format XSD with logical view diagram](files/simple_if.pdf "FOP IF XSD"),
* [complete report in PDF format for Apache FOP’s intermediate format XSD with logical view diagram](files/complete_if.pdf "FOP IF XSD"),
* [complete report in HTML format for Apache FOP with outline view diagram](files/complete_fop.html "FOP XSD"),
* [complete report in PDF for Apache Maven POM](files/complete_maven.pdf "Maven XSD").

The devel branch for the feature is 167-betterxsddoc (not yet pushed).