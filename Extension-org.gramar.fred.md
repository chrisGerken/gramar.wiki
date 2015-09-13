The core set of Gramar production tags and XPath functions.

## Tags

The org.gramar.base extension provides the following production markup tags

* [[addElement|Extension-org.gramar.fred-Tag-addElement]] - adds a new child element for a specified node
* addTextElement
* choose
* copyFile
* dump

## XPath functions

* fn1
* fn2


## Usage

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>
