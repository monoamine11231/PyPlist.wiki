## What is PyPlist?
PyPlist is a simple and lightweight library based on xml.etree package, for parsing, converting, modifying and creating new XML property lists. The PyPlist package includes four modules that are described bellow.

> **pyplist.tree** - Includes the PlistElement class that is used to modify a plist tree and create new plist nodes and sub-nodes<br/>
> **pyplist.convert** - Includes methods for parsing and converting a plist tree to different python objects<br/>
> **pyplist.namespace** - A module for updating and editing the tag namespace<br/>
> **pyplist.parser** - A backend module based on expat that handles string parsing<br/>

### Plist format
The XML property list format is a typed format based on XML tags that represent different objects. Currently, Apple's XML property list format supports dictionaries, arrays, integers, floats, strings, booleans, data (encoded in base64) and dates in ISO format.

The property list format can be seen bellow:<br/>
![Plist format](https://imgur.com/download/VZrCvIb/)