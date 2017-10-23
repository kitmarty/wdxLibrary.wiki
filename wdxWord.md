wdxWord - output object (Javascript object). Several output objects can be created in one report.

#### *Constructor:*

```js
var oOutput  = new wdxWord();
```
#### *Methods:*
---
##### createStyle ([wdxSimpleStyle](wdxSimpleStyle))

Creates 'native' style of the document.
Minimal wdxSimpleStyle contains style type, style name and base type:
`{STYLE_TYPE:wdxConstants.STYLE_TYPE_PAR,STYLE_NAME:"Custom style by wdxLibrary",STYLE_BASED_ON:"Base"}`

return [**wdxSimpleStyle**](wdxSimpleStyle)

---
##### createNum()

Creates numbering in the document.

return [**wdxWordNum**](wdxWordNum)

---
##### setSettings ([wdxSimpleStyle](wdxSimpleStyle))

Sets properties of the document.

---
##### writeReport([filename])

Adds file to output.
