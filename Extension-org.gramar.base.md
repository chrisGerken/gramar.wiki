The core set of Gramar production tags and XPath functions.

The org.gramar.base extension provides the following production markup tags

* addElement
* addTextElement
* choose
* copyFile
* dump

## XPath functions

* camelCase
* cardinality
* className
		
## Usage

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

## Tags
