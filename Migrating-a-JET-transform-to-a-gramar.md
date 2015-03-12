# JET to Gramar migration

## XPath functions
Non-standard XPath functions (e.g. uppercaseFirst) need to have a namespace prefix (usually 'c:') added
* isVariableDefined: place variable name in quotes
* camelCase
* uppercaseFirst
* lowercaseFirst

## Taglib prefixes
All tags are now in the c: library.  That means you need to change ws: and f: custom tags to c:

## Custom Tags

