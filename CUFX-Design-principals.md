1.	CUFX standards are consistent with W3C nomenclature.
2.	Simple and complex types by name are defined one time.
3.	Elements that appear in multiple XSDs are recommended to have the root definition in common.xsd.
4.	Complex types must contain a minimum of 2 elements. This is to prevent the Microsoft serialization error. 
5.	Enumerations when applied are intended to be well defined and typically static in nature.  Element value populations that are significantly divergent or subject to frequent changes or updates should be avoided from constraining the standard. 
6.	In the case that [element] enumerations are used and are subject to a response of ‘other’, then an additional element of other[ElementName] of type string should also be present to describe the nature of the ‘other’ element value. 
7.	CUFX Message classes are always composed of 3 object sets. 
a.	The messageContext
b.	The object filter
c.	The objectList 
8.	The objectFilter should contain all primary and secondary keys necessary to successful identify a unique instance of the object for the purpose of queries or updates. 
9.	The primary object of a given xsd definition will contain an instance of customData as the last element in the complex type definition. 
10.	The filter of a given object definition will contain an instance of customData as the last element in the complex type definition.  
11.	customData may occur on multiple levels of the type definitions. 
12.	XSD object definitions will have as their root (global) element definition an [element]List. 
13.	All complex type list definitions will contain extension base="common:ListBase”.
14.	All optional field populations shall contain minOccurs="0" maxOccurs="1".
15.	All types, elements, and enumeration values should include documentation in the form of an annotation; especially if greater clarity is needed. 
16.	PascalCase is used for type names.
17.	camelCase is used for element names.
18.	Acronyms should be avoided. 
19.	Abbreviations should be avoided.
20.	Xsds names should not include the name list
1. 