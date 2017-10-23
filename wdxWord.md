**wdxWord** - output object (Javascript object). Several output objects can be created in one report.

### *Constructor:*

```js
var oOutput  = new wdxWord();
```
### *Methods:*
---
#### createStyle ([wdxSimpleStyle](wdxSimpleStyle))

Creates 'native' style of the document.
Minimal wdxSimpleStyle in this case contains style type, style name and base type:
`{STYLE_TYPE:wdxConstants.STYLE_TYPE_PAR,STYLE_NAME:"Custom style by wdxLibrary",STYLE_BASED_ON:"Base"}`.

Parameters:

* [wdxSimpleStyle](wdxSimpleStyle)

Returns:
* [wdxWordStyle](wdxSimpleStyle)

---
#### createNum ()

Creates numbering item in the document.

Returns:
* [wdxWordNum](wdxWordNum)

---
#### setSettings ([wdxSimpleStyle](wdxSimpleStyle))

Sets properties of the document.

see [wdxPropertyList](wdxPropertyList)

---
#### writeReport ([filename])

Adds file to output.

Parameters:
* filename [optional] - name of output file with extension.

Returns:
* void

---
#### outSection ([wdxSimpleStyle](wdxSimpleStyle))

Creates new section in the current document.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the section

Returns:
* [wdxWordSection](wdxWordSection)

---
#### outLine ([wdxSimpleStyle](wdxSimpleStyle))

Creates new paragraph in the current section.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the paragraph

Returns:
* [wdxWordParagraph](wdxWordParagraph)

---
#### outText (text,[wdxSimpleStyle](wdxSimpleStyle))

Creates new run in the current paragraph (outputs text).

Parameters:
* text - text for output.
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the run

Returns:
* [wdxWordRun](wdxWordRun)

---
#### outTable ([wdxSimpleStyle](wdxSimpleStyle))

Creates new table in the current section. This function starts output of the table. It must end with [endTable](#endTable).

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the table

Returns:
* [wdxWordTable](wdxWordTable)

---
#### outRow([wdxSimpleStyle](wdxSimpleStyle))

Creates new row in the current table.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the row

Returns:
* [wdxWordRun](wdxWordRun)

---
#### outCell([wdxSimpleStyle](wdxSimpleStyle))

---
#### endTable()

---
#### outHyperlink(text,internalLink,externalLink,[wdxSimpleStyle](wdxSimpleStyle))

---
#### addBookmarkStart()

---
#### addBookmarkEnd()

---
#### outFootnote([wdxSimpleStyle](wdxSimpleStyle),[wdxSimpleStyleP](wdxSimpleStyle),[wdxSimpleStyleR](wdxSimpleStyle))

---
#### endFootnote()

---
#### outEndnote([wdxSimpleStyle](wdxSimpleStyle),[wdxSimpleStyleP](wdxSimpleStyle),[wdxSimpleStyleR](wdxSimpleStyle))

---
#### endEndnote()

---
#### outGraphic(picData,extension,param1,param2)

---
#### outEmbeddedFile(objData,extension)

---
#### outField(field,[wdxSimpleStyle](wdxSimpleStyle))

---
#### outHeader(type)

---
#### endHeader()

---
#### outFooter(type)

---
#### endFooter()

---
#### outBreak(wdxWordSimpleBr,wdxWordSimpleR)

---
