contains the core set of Gramar tags and functions

## Tags

The org.gramar.base extension provides the following production markup tags


* [[<c:**addElement**  select=""  name=""  var="">|Extension-org.gramar.base-Tag-addElement]] - adds a new child node with a given name to a given node in the model.

* [[<c:**addTextElement**  select=""  name="">|Extension-org.gramar.base-Tag-addTextElement]] - adds a new child text node with a given name to a given node in the model.

* [[<c:**choose**>|Extension-org.gramar.base-Tag-choose]] - 

* [[<c:**copyFile**>|Extension-org.gramar.base-Tag-copyFile]] - 

* [[<c:**dump**>|Extension-org.gramar.base-Tag-dump]] - 

* [[<c:**file**>|Extension-org.gramar.base-Tag-file]] - 

* [[<c:**folder**  path="">|Extension-org.gramar.base-Tag-folder]] - creates a new folder with the given name if that folder does not already exist.

* [[<c:**flow**>|Extension-org.gramar.base-Tag-flow]] - 

* [[<c:**flowContent**>|Extension-org.gramar.base-Tag-flowContent]] - 

* [[<c:**formatNow**  pattern="">|Extension-org.gramar.base-Tag-formatNow]] - writes the current time using the format specified.

* [[<c:**get**>|Extension-org.gramar.base-Tag-get]] - 

* [[<c:**if**>|Extension-org.gramar.base-Tag-if]] - 

* [[<c:**include**>|Extension-org.gramar.base-Tag-include]] - 

* [[<c:**initialCode**>|Extension-org.gramar.base-Tag-initialCode]] - 

* [[<c:**iterate**  select=""  var=""  delimeter="">|Extension-org.gramar.base-Tag-iterate]] - Iterates over a collection of nodes.

* [[<c:**loadContent**  var="">|Extension-org.gramar.base-Tag-loadContent]] - parses the content of the tag into a secondary DOM.

* [[<c:**milliseconds**>|Extension-org.gramar.base-Tag-milliseconds]] - resolves to the current epoch time in milliseconds.

* [[<c:**otherwise**>|Extension-org.gramar.base-Tag-otherwise]] - 

* [[<c:**project**  name="">|Extension-org.gramar.base-Tag-project]] - creates a new project with the given name if that project does not already exist.

* [[<c:**RemoveElemet**  select="">|Extension-org.gramar.base-Tag-RemoveElemet]] - adds a node from the model.

* [[<c:**set**  select=""  name="">|Extension-org.gramar.base-Tag-set]] - Sets the value of an attribute on a given node to the resolved content of the tag.

* [[<c:**setVariable**  select=""  var="">|Extension-org.gramar.base-Tag-setVariable]] - Sets a context variable to the resolved value of an XPath expression.

* [[<c:**stringTokens**  string=""  var=""  delimeter=""  delimetedBy=""  reverse="">|Extension-org.gramar.base-Tag-stringTokens]] - Parses a string into tokens and iterates over the tokens.

* [[<c:**userRegion**>|Extension-org.gramar.base-Tag-userRegion]] - 

* [[<c:**when**>|Extension-org.gramar.base-Tag-when]] - 

## XPath functions

* [[c:**camelCase**(term)|Extension-org.gramar.base-Function-camelCase]] - returns a single-token string from the given text where whitespace has been removed and the first character of each token has been upper-cased 
* [[c:**cardinality**(expression, cards)|Extension-org.gramar.base-Function-cardinality]] - returns a boolean value depending on whether the cardinality of the collection of nodes is present in the cards string
* [[c:**className**(fqn)|Extension-org.gramar.base-Function-className]] - returns the class name from a given fully-qualified Java class name
* [[c:**isVariableDefined**(varname)|Extension-org.gramar.base-Function-isVariableDefined]] - returns whether the specified variable has an associated value in the Gramar context
* [[c:**lowercaseFirst**(term)|Extension-org.gramar.base-Function-lowercaseFirst]] - returns the given string value with the first character appropriately lower-cased
* [[c:**lower-case**(term)|Extension-org.gramar.base-Function-lower-case]] - returns the given string value with every character appropriately lower-cased
* [[c:**packageName**(fqn)|Extension-org.gramar.base-Function-packageName]] - returns the package name from a given fully-qualified Java class name
* [[c:**singleToken**(term)|Extension-org.gramar.base-Function-singleToken]] - returns a single-token string from the given text where whitespace has been removed and the first character of each token, except the first, has been uppercased
* [[c:**sort**(collection, key, options)|Extension-org.gramar.base-Function-sort]] - sorts and returns the given collection using the key XPath expression to calculate a sort key for each node in the collection.
* [[c:**unique**(collection, key)|Extension-org.gramar.base-Function-unique]] - filters and returns the given collection using the key XPath expression to calculate a key for each node in the collection.
* [[c:**uppercaseFirst**(term)|Extension-org.gramar.base-Function-uppercaseFirst]] - returns the given string value with the first character appropriately upper-cased
* [[c:**upper-case**(term)|Extension-org.gramar.base-Function-upper-case]] - returns the given string value with every character appropriately upper-cased

## Usage and examples

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

Return to [[org.gramar.base|Extension-org.gramar.base]]
