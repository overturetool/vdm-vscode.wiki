VDM can be embedded in an alternative source like a word document by wrapping the VDM source code with the tag `%%VDM%%`. Any VDM source code wrapped with the tag will be extracted automatically from supported sources if included in a VDM project.
Currently the sources `.doc`, `.docx` and `.odt` are supported natively.

Note that formatting information is ignored by the extraction process. So different fonts, colours and effects can be used to make the embedded VDM source clearer. The %%VDM%% markers themselves can also be obscured.

# Extending Supported Sources
VDMJ allows for an arbitrary format reader to be plugged into the system. The reader have to implement the interface `ExternalFormatReader`, which requires the reader to produce an `InputStreamReader` that contains the extracted source. An example of a PDF reader can be found in the [VDMJ examples project](https://github.com/nickbattle/vdmj/tree/master/examples/pdfreader).

The reader can be plugged in to VDMJ by adding it to the VDMJ property `vdmj.parser.external_readers`. Any VDMJ property can be changed using the command `Change Project Wide VDMJ Properties`.