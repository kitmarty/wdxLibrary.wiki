**wdxWord** - output object (Javascript object). Several output objects can be created in one report.

### *Constructor:*

```js
var oOutput  = new wdxWord();
```
### *Methods:*

* [createStyle](#createstylewdxsimplestyle)
* [createNum](#createnum)
* [setSettings](#setsettingswdxsimplestyle)
* [writeReport](#writereportfilename)
* [outSection](#outsectionwdxsimplestyle)
* [outLine](#outlinewdxsimplestyle)
* [outText](#outtexttextwdxsimplestyle)
* [outTable](#outtablewdxsimplestyle)
* [outRow](#outrowwdxsimplestyle)
* [outCell](#outcellwdxsimplestyle)
* [outHyperlink](#outhyperlinktextinternallinkexternallinkwdxsimplestyle)
* [outFootnote](#outfootnotewdxsimplestylewdxsimplestylepwdxsimplestyler)
* [outEndnote](#outendnotewdxsimplestylewdxsimplestylepwdxsimplestyler)
* [outGraphic](#outgraphicpicDataextensionparam1param2)
* [outEmbeddedFile](#outembeddedfileobjdataextension)
* [outField](#outfieldfieldwdxsimplestyle)
* [outHeader](#outheadertype)
* [outFooter](#outfootertype)
* [outBreak](#outbreakwdxsimplestylebrwdxsimplestyler)

---
#### createStyle([wdxSimpleStyle](wdxSimpleStyle))

Creates 'native' style of the document.
Minimal wdxSimpleStyle in this case contains style type, style name and base type:
`{STYLE_TYPE:wdxConstants.STYLE_TYPE_PAR,STYLE_NAME:"Custom style by wdxLibrary",STYLE_BASED_ON:"Base"}`.

Parameters:

* [wdxSimpleStyle](wdxSimpleStyle)

Returns:
* [wdxWordStyle](wdxSimpleStyle)

---
#### createNum()

Creates numbering item in the document.

Returns:
* [wdxWordNum](wdxWordNum)

---
#### setSettings([[wdxSimpleStyle](wdxSimpleStyle)])

Sets properties of the document.

see [wdxPropertyList](wdxPropertyList)

---
#### writeReport([filename])

Adds file to output.

Parameters:
* filename [optional] - name of output file with extension.

Returns:
* void

---
#### outSection([[wdxSimpleStyle](wdxSimpleStyle)])

Creates new section in the current document.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the section.

Returns:
* [wdxWordSection](wdxWordSection)

---
#### outLine([[wdxSimpleStyle](wdxSimpleStyle)])

Creates new paragraph in the current section.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the paragraph.

Returns:
* [wdxWordParagraph](wdxWordParagraph)

---
#### outText(text,[[wdxSimpleStyle](wdxSimpleStyle)])

Creates new run in the current paragraph (outputs text).

Parameters:
* text - text for output.
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the run.

Returns:
* [wdxWordRun](wdxWordRun)

---
#### outTable([wdxSimpleStyle](wdxSimpleStyle))

Creates new table in the current section. This function starts output of the table. outTable() must end with [endTable](#endtable).

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the table.

Returns:
* [wdxWordTable](wdxWordTable)

---
#### outRow([wdxSimpleStyle](wdxSimpleStyle))

Creates new row in the current table.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the row.

Returns:
* [wdxWordRow](wdxWordRow)

---
#### outCell([wdxSimpleStyle](wdxSimpleStyle))

Creates new cell in the current row. After adding cell you can create paragraphs (outLine) inside it.

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the row.

Returns:
* [wdxWordCell](wdxWordCell)

---
#### endTable()

Ends current table.

Returns:
* void

---
#### outHyperlink(text,internalLink,[externalLink,[wdxSimpleStyle](wdxSimpleStyle)])

Creates new hyperlink in the current paragraph. Hyperlink can be *internal* and points to bookmark and it also can be *external* and points to web address.

Parameters:
* text - text of the hyperlink.
* internalLink - name(String) of bookmark hyperlink points to. If hyperlink is external then `internalLink` is `null`.
* externalLink - web address(String). If hyperlink is internal then `externalLink` is `null`.
* [wdxSimpleStyle](wdxSimpleStyle) - properties of the hyperlink. Default style of hyperlink is blue underlined text. By using wdxSimpleStyle it can be changed.

Returns:
* [wdxWordHyperlink](wdxWordHyperlink)

---
#### addBookmarkStart([name,hidden])

Creates new bookmark start in the current section. If it's called inside the paragraph the link will point to place after this paragraph.

Parameters:
* name - name of bookmark. Can be `=null`. Then bookmark name will be equal `bookmark[id]`, where `[id]` is counter.
* hidden - `true`, if the bookmark is hidden.

Returns:
* [wdxWordStartBookmark](wdxWordStartBookmark)

---
#### addBookmarkEnd()

Creates new bookmark end in the current section.

Returns:
* [wdxWordEndBookmark](wdxWordEndBookmark)

---
#### outFootnote([[wdxSimpleStyle](wdxSimpleStyle),[wdxSimpleStyleP](wdxSimpleStyle),[wdxSimpleStyleR](wdxSimpleStyle)])

Adds footnote reference to the current paragraph and start new footnote of the page. outFootnote must end with [endFootnote](#endfootnote). Parameters of the reference (digits, letters etc) are defined in the section properties.
**Cursor goes to the footnote.**

Parameters:
* wdxSimpleStyle - style of reference. Default style of reference is superscript text.
* wdxSimpleStyleP - style of the first footnote paragraph (bottom of the page).
* wdxSimpleStyleR - style of the first run inside the first paragraph that contains footnote reference from the text.

Returns:
* [wdxWordFootnote](wdxWordFootnote)

---
#### endFootnote()

Ends footnote. **Cursor goes to the place after footnote reference in the text.**

Returns:
* void

---
#### outEndnote([[wdxSimpleStyle](wdxSimpleStyle),[wdxSimpleStyleP](wdxSimpleStyle),[wdxSimpleStyleR](wdxSimpleStyle)])

Adds endnote reference to the current paragraph and start new endnote. outEndnote must end with [endEndnote](#endendnote). Parameters of the reference (digits, letters etc) are defined in the section properties.
**Cursor goes to the endnote.**

Parameters:
* [wdxSimpleStyle](wdxSimpleStyle) - style of the reference. Default style of the reference is superscript text.
* [wdxSimpleStyleP](wdxSimpleStyle) - style of the first endnote paragraph (bottom of the page).
* [wdxSimpleStyleR](wdxSimpleStyle) - style of the first run inside the first paragraph that contains endnote reference from the text.

Returns:
* [wdxWordEndnote](wdxWordEndnote)

---
#### endEndnote()

Ends endnote. **Cursor goes to the place after endnote reference in the text.**

Returns:
* void

---
#### outGraphic(picData,extension[,param1,param2])

Outputs graphic to the file.

Parameters:
* picData - ModelGraphic(Aris class). Model.Graphic().
* picData - java.io.File.
* picData - byte array.
* extension - extension of the graphic file. wdxConstants can be used.
* param1 - width of the picture. If param2 is `null` then param1 means picture size in percents.
* param2 - height of the picture.

Returns:
* [wdxWordPicture](wdxWordPicture)

---
#### outEmbeddedFile(objData,extension)

Outputs embedded file.

Parameters:
* objData - byte array.
* extension - extension of the embedded file.

Returns:
* [wdxWordEmbeddedObject](wdxWordEmbeddedObject)

---
#### outField(field,[[wdxSimpleStyle](wdxSimpleStyle)])

Outputs field of the document. For example (page number, toc, etc).

Parameters:
* field - field string (ECMA standard).
* [wdxSimpleStyle](wdxSimpleStyle) - style of the field.

Returns:
* [wdxWordFieldSimple](wdxWordFieldSimple)

---
#### outHeader([type])

Creates new header of the section. outHeader() must end with endHeader(). **Cursor goes to the header.**

Parameters:
* type - type of header. See [wdxConstants](wdxConstants).

Returns:
* [wdxWordHeader](wdxWordHeader)

---
#### endHeader()

Ends header. **Cursor goes to the place in text where outHeader() has been called.**.

Returns:
* void

---
#### outFooter([type])

Creates new footer of the section. outFooter() must end with endFooter(). **Cursor goes to the footer.**

Parameters:
* type - type of the footer. See [wdxConstants](wdxConstants).

Returns:
* [wdxWordFooter](wdxWordFooter)

---
#### endFooter()

Ends footer. **Cursor goes to the place in text where outFooter() has been called.**

Returns:
* void

---
#### outBreak([[wdxSimpleStyleBr](wdxSimpleStyle),[wdxSimpleStyleR](wdxSimpleStyle)])

Outputs new break.

Parameters:
* [wdxSimpleStyleBr](wdxSimpleStyle) - type of the break, using wdxSimpleStyle.
* [wdxSimpleStyleR](wdxSimpleStyle) - style of the break.

Returns:
* [wdxWordBreak](wdxWordBreak)

---
