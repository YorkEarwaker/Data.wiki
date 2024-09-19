Transformations

Pipelines, document transformation, file format conversion, 

ETL Extract, Transform, Load, structured data and smaller data volumes, better quality control and data governance

ELT Extract, Load, Transform, large data volumes, ustructured data, complex tranformations, reduced latecy and faster data laoding

Cleansing, data wrangling, 

XProc pipelines
<todo: table as for xslt>


XSLT data transformations

|          Input Documents              |      Transformation Application       |       Output Documents           |
| :-----------------------------------  | :-----------------------------------  | :------------------------------  |
| XML Input, data to transform     >>>> |                                       |                                  |
|                                       |  >>>> XSLT Porcessor, & bespoke code  |  >>>>  Result Documents, output  |
| XSLT Code, transformation rules  >>>> |                                       |                                  |


Transformation
* XML W3C, [WS](https://www.xml.com/) input, throughput, output
* XProc W3C, [WP](https://en.wikipedia.org/wiki/XProc), [WS](https://xproc.org/), an XML transformaiton language, pipelines, xml, xhtml, text, json, binary 
* XSLT W3C, [WP](https://en.wikipedia.org/wiki/XSLT), transformation rules
* Regular expressions - supported in XSLT 2.0, aka rational expressions, 

Data model throughput
* XSD W3C, schema for xml docs, 
* XSL W3C, styesheet for xml docs, 
* XQuery W3C, querying xml docs
* XPath W3C, navigating xml docs
* XDM - XQuery & XPath Data Model
* XSL FO W3C, output to PDF, Postscript, to be depricated? discontinued in 2013?
* XForms W3C, programitic, 

Data input - XSLT will only take XML conformant things as data imput
* XML
* RDB tables, as XML
* GIS, as XML
* XML output from others sources

To data i/o - the linked data world of things, non XML conformant things must first be parsed and transformed to XML by means other than XSLT processor, 
* JSON WP, serialisation
* CSV WP, flat file, comman speparated 
* RDF  W3C, WP, SPO triples
* OWL  W3C, WP, ontology
* HTML IETF, WP, presentation

To print
* PDF Adobe
* PostScript Adobe?

To image?
* PNG? 
* A N Other?

XSLT 3.0 support for
* Java
* .NET
* C/C++
* Python
* PHP
* Node.js

Browser
* XSLT 3.0 JavaScript lib can be hosted in browser
* Modern browser native support for XSLT 1.0

Tools
* Cocoon, [WP](https://en.wikipedia.org/wiki/Apache_Cocoon), ASF, 
* XML Calabash [WS](http://xmlcalabash.com/) open source XProc processor, 
* MorganaXProc [WS](http://www.xml-project.com/), open source XProc processor, 
* OpenRefine, [WS](https://openrefine.org/) convert to RDF, cleansing messy data, transformations, 
* OntoRefine, [WS](https://www.ontotext.com/products/ontotext-refine/) convert to RDF, 

Libs

XSLT libs
* libxslt - C, XSLT 1.0, & more, GNOME
* libxml2 - C, XML parsing, GNOME
* Saxon - Java, JavaScript, .NET, open/closed source, XSLT 3.0, ... WS
* Xalan - Java, C++, XSLT 1.0, XPath 1.0, ASF, [WS](https://xalan.apache.org/)

RDF libs - some or all of; graph manipulation, serialization, querying, reasoning, strorage
* RDFLib - Python, server side, graph interface, store in memory & persistent
* EasyRDF - PHP, server side, 
* ApacheJena - Java, server side
* reflib.js - JavaScript, client side, reasoner (inference reasoing)
* node-rdf - , , data storage
* RDF-Ext - , , data storage
* sparql-spin-js3 - , , parsing (Turtle, SPARQL, )

Command line processors
* many of the software libraries listed elsewhere.
* xsltproc - Linux/macOS
* xml2json - Linus/macOS
* msxsl - Windows - discontinued, posed secutiry threat

Examples
* xsltproc transform.xsl hello_world.csv > hello_world.xml
* xsltproc transform.xsl hello_world.csv | xml2json -i xml -o json > hello_world.json

File extensions
* xml, xaml, xsl, xslt, xsd, dtd, xul, kml, svg, mxml, xsml, 
* json, n3, owl, rdf, rdfs, ttl, ... 
* html, xhtml, pdf, 
* fo?
* <todo: others to list, >

References
* Comparison of RDFJS libraries, W3C, [WS](https://www.w3.org/community/rdfjs/wiki/Comparison_of_RDFJS_libraries)
* Comparison of XML editors, [WP](https://en.wikipedia.org/wiki/Comparison_of_XML_editors)

