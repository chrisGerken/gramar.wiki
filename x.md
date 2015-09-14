contains the core set of Gramar tags and functions

## Tags

The org.gramar.base.x extension provides the following production markup tags

* [[addElement|Extension-org.gramar.base.x]] - adds a new child node with a given name to a given node in the model.
* [[addTextElement|Extension-org.gramar.base.x]] - adds a new child text node with a given name to a given node in the model.  The content of the addTextElement tag becomes the text content of the new text node.
* [[choose|Extension-org.gramar.base.x]] - 
* [[copyFile|Extension-org.gramar.base.x]] - 
* [[dump|Extension-org.gramar.base.x]] - 
* [[file|Extension-org.gramar.base.x]] - 
* [[folder|Extension-org.gramar.base.x]] - 
* [[flow|Extension-org.gramar.base.x]] - 
* [[flowContent|Extension-org.gramar.base.x]] - 
* [[formatNow|Extension-org.gramar.base.x]] - 
* [[get|Extension-org.gramar.base.x]] - 
* [[if|Extension-org.gramar.base.x]] - 
* [[include|Extension-org.gramar.base.x]] - 
* [[initialCode|Extension-org.gramar.base.x]] - 
* [[iterate|Extension-org.gramar.base.x]] - 
* [[loadContent|Extension-org.gramar.base.x]] - 
* [[milliseconds|Extension-org.gramar.base.x]] - 
* [[otherwise|Extension-org.gramar.base.x]] - 
* [[project|Extension-org.gramar.base.x]] - 
* [[RemoveElemet|Extension-org.gramar.base.x]] - 
* [[set|Extension-org.gramar.base.x]] - 
* [[setVariable|Extension-org.gramar.base.x]] - 
* [[stringTokens|Extension-org.gramar.base.x]] - 
* [[userRegion|Extension-org.gramar.base.x]] - 
* [[when|Extension-org.gramar.base.x]] - 

## XPath functions

* [[camelCase|Extension-org.gramar.base.x-Function-camelCase]] - 
* [[cardinality|Extension-org.gramar.base.x-Function-cardinality]] - 
* [[className|Extension-org.gramar.base.x-Function-className]] - 
* [[isVariableDefined|Extension-org.gramar.base.x-Function-isVariableDefined]] - 
* [[lowercaseFirst|Extension-org.gramar.base.x-Function-lowercaseFirst]] - 
* [[lower-case|Extension-org.gramar.base.x-Function-lower-case]] - 
* [[packageName|Extension-org.gramar.base.x-Function-packageName]] - 
* [[singleToken|Extension-org.gramar.base.x-Function-singleToken]] - 
* [[sort|Extension-org.gramar.base.x-Function-sort]] - 
* [[unique|Extension-org.gramar.base.x-Function-unique]] - 
* [[uppercaseFirst|Extension-org.gramar.base.x-Function-uppercaseFirst]] - 
* [[upper-case|Extension-org.gramar.base.x-Function-upper-case]] - 


## Usage and examples

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

Return to [[org.gramar.base.x|Extension-org.gramar.base.x]]

fred
