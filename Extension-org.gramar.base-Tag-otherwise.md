
## otherwise Tag

The otherwise tag provides a "last-resort" case for a containing choose tag.  If no when tags in that choose tag test true, the contents of the otherwise tag become the processing result of the choose tag.



## Usage and examples

Place a `taglib` element within `<taglibs>` element in the **gramar.config** file in the root of your gramar:

    <taglibs>
        <taglib  prefix="c" extension="org.gramar.base" />
    </taglibs>

Return to [[org.gramar.base|Extension-org.gramar.base]]


