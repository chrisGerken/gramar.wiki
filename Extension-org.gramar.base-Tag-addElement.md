
## addElement Tag

The addElement tag adds a new child node with a given name to a given node in the model.


* node ** select ** - ** (required) ** An XPath expression resolving to the node to which a new child node is to be added 
* string ** name ** - ** (required) ** The element name of the new child node 
* string ** var ** -  The context variable name to be associated with the new child node 

## Usage and examples

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

Return to [[org.gramar.base|Extension-org.gramar.base]]


