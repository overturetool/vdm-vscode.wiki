VDM content in any VDM document can be wrapped in LaTeX by marking the start of a VDM content section with the keyword `\begin{}` and end it with the keyword `\end{}`. Any content outside such a scope is then considered to be LaTeX.
If the VDM document is to start with LaTeX, the document must begin with either of the following keywords: `%comment`, `\section` and `\subsection`.
This will treat any content starting from the keyword and until the keyword `\begin{}` is encountered as LaTeX.

The extension sets the default appearance of LaTeX content in VDM documents to have the colour `#7c7c7c` and an _italic_ font style.
This can be changed by defining the following configuration in the `settings.json` file, substituting the value of "fontStyle" and "foreground":
`
"configurationDefaults": {
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      {
        "scope": "meta.embedded.latex", 
***

        "settings": {
            "fontStyle": "italic",
            "foreground": "#7c7c7c"
          }
      }
    ]
  }
}`
aa
***
aaa
***
aa