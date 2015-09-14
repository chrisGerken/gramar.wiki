contains the core set of Gramar tags and functions

## Tags

The org.gramar.base extension provides the following production markup tags

* [[&lt;c:addElement  select=""  name=""  var=""&gt;|Extension-org.gramar.base-Tag-addElement]] - adds a new child node with a given name to a given node in the model.
* [[&lt;c:addTextElement  select=""  name=""&gt;|Extension-org.gramar.base-Tag-addTextElement]] - adds a new child text node with a given name to a given node in the model.
* [[&lt;c:choose  select=""&gt;|Extension-org.gramar.base-Tag-choose]] - provides case-style conditional logic.  The choose tag will have nested some number of when tags and possibly an otherwise tag.  The first when tag to test true will be resolved to become the processing result of the entire choose tag.  If no when tag tests true and an otherwise tag is present, the otherwise tag is resolved to produce the result of the entire choose tag.
* [[&lt;c:copyFile  target=""  source=""  replace=""&gt;|Extension-org.gramar.base-Tag-copyFile]] - copies a binary file from within the gramar to the output file store..
* [[&lt;c:dump  select=""&gt;|Extension-org.gramar.base-Tag-dump]] - Writes a string representation of the specified node and its children.
* [[&lt;c:file  path=""  template=""  replace=""&gt;|Extension-org.gramar.base-Tag-file]] - copies a binary file from within the gramar to the output file store.
* [[&lt;c:folder  path=""&gt;|Extension-org.gramar.base-Tag-folder]] - creates a new folder with the given name if that folder does not already exist.
* [[&lt;c:flow&gt;|Extension-org.gramar.base-Tag-flow]] - Allows for the text flow of the tag's content across several lines of output where each line must have a constant prefix, such as with a Javadoc comment.
* [[&lt;c:flowContent  width=""&gt;|Extension-org.gramar.base-Tag-flowContent]] - scopes the actual content to be flowed.  The width attribute specifies the maximum length of each line of flowed text.  The template content before the flowContent tag but after the containing flow tag is the prefix to be prepended to each flowed line of text.
* [[&lt;c:formatNow  pattern=""&gt;|Extension-org.gramar.base-Tag-formatNow]] - writes the current time using the format specified.
* [[&lt;c:get  select=""&gt;|Extension-org.gramar.base-Tag-get]] - Resolves to the string representation of the value of an XPath expression
* [[&lt;c:if  test=""  var=""&gt;|Extension-org.gramar.base-Tag-if]] - Evaluates an XPath expression and processes the tag content if the value is true.
* [[&lt;c:include  template=""  restore=""&gt;|Extension-org.gramar.base-Tag-include]] - Processes another template in the gramar in-line as resolves to the text content produced by that template.
* [[&lt;c:initialCode&gt;|Extension-org.gramar.base-Tag-initialCode]] - Scopes a region of template processing that might be modified by the user after generation and should therefore be kept (not overwritten on subsequent gramar invocations).
* [[&lt;c:iterate  select=""  var=""  delimeter=""&gt;|Extension-org.gramar.base-Tag-iterate]] - Iterates over a collection of nodes.
* [[&lt;c:loadContent  var=""&gt;|Extension-org.gramar.base-Tag-loadContent]] - parses the content of the tag into a secondary DOM.
* [[&lt;c:milliseconds&gt;|Extension-org.gramar.base-Tag-milliseconds]] - resolves to the current epoch time in milliseconds.
* [[&lt;c:otherwise&gt;|Extension-org.gramar.base-Tag-otherwise]] - provides a "last-resort" case for a containing choose tag.  If no when tags in that choose tag test true, the contents of the otherwise tag become the processing result of the choose tag.
* [[&lt;c:project  name=""&gt;|Extension-org.gramar.base-Tag-project]] - creates a new project with the given name if that project does not already exist.
* [[&lt;c:RemoveElemet  select=""&gt;|Extension-org.gramar.base-Tag-RemoveElemet]] - adds a node from the model.
* [[&lt;c:set  select=""  name=""&gt;|Extension-org.gramar.base-Tag-set]] - Sets the value of an attribute on a given node to the resolved content of the tag.
* [[&lt;c:setVariable  select=""  var=""&gt;|Extension-org.gramar.base-Tag-setVariable]] - Sets a context variable to the resolved value of an XPath expression.
* [[&lt;c:stringTokens  string=""  var=""  delimeter=""  delimetedBy=""  reverse=""&gt;|Extension-org.gramar.base-Tag-stringTokens]] - Parses a string into tokens and iterates over the tokens.
* [[&lt;c:userRegion&gt;|Extension-org.gramar.base-Tag-userRegion]] - scopes a region of template processing that might be modified by the user after generation and should therefore be kept (not overwritten on subsequent gramar invocations).
* [[&lt;c:when  test=""&gt;|Extension-org.gramar.base-Tag-when]] - acts as a single case clause for a containing choose tag. Within a choose tag's scope, the first when tag to test true will become the processing result of the entire choose tag.

## XPath functions

* [[c:camelCase(term)|Extension-org.gramar.base-Function-camelCase]] - returns a single-token string from the given text where whitespace has been removed and the first character of each token has been upper-cased 
* [[c:cardinality(expression, cards)|Extension-org.gramar.base-Function-cardinality]] - returns a boolean value depending on whether the cardinality of the collection of nodes is present in the cards string
* [[c:className(fqn)|Extension-org.gramar.base-Function-className]] - returns the class name from a given fully-qualified Java class name
* [[c:isVariableDefined(varname)|Extension-org.gramar.base-Function-isVariableDefined]] - returns whether the specified variable has an associated value in the Gramar context
* [[c:lowercaseFirst(term)|Extension-org.gramar.base-Function-lowercaseFirst]] - returns the given string value with the first character appropriately lower-cased
* [[c:lower-case(term)|Extension-org.gramar.base-Function-lower-case]] - returns the given string value with every character appropriately lower-cased
* [[c:packageName(fqn)|Extension-org.gramar.base-Function-packageName]] - returns the package name from a given fully-qualified Java class name
* [[c:singleToken(term)|Extension-org.gramar.base-Function-singleToken]] - returns a single-token string from the given text where whitespace has been removed and the first character of each token, except the first, has been uppercased
* [[c:sort(collection, key, options)|Extension-org.gramar.base-Function-sort]] - sorts and returns the given collection using the key XPath expression to calculate a sort key for each node in the collection.
* [[c:unique(collection, key)|Extension-org.gramar.base-Function-unique]] - filters and returns the given collection using the key XPath expression to calculate a key for each node in the collection.
* [[c:uppercaseFirst(term)|Extension-org.gramar.base-Function-uppercaseFirst]] - returns the given string value with the first character appropriately upper-cased
* [[c:upper-case(term)|Extension-org.gramar.base-Function-upper-case]] - returns the given string value with every character appropriately upper-cased

## Usage and examples

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

Return to [[org.gramar.base|Extension-org.gramar.base]]
