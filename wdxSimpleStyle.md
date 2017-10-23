**wdxSimpleStyle** - JS object which describes properties of output elements.
It has next scheme: `{property1:value1, property2:value2, ...}`. You can use only properties you need and don't describe all the properties particular element has.

List of properties is editable. If you find in ECMA standards property you need to use and wdxLibrary doesn't contain it, just add the property to the source file of wdxLibrary.js and use it.

Below part of wdxLibrary.js is presented:
```js
var x2006 = org.openxmlformats.schemas.wordprocessingml.x2006.main;
...
var wdxConstants = {
    SCR_SUPERSCRIPT:                x2006.STVerticalAlignRun.SUPERSCRIPT,
    SCR_SUBSCRIPT:                  x2006.STVerticalAlignRun.SUBSCRIPT,
    SCR_BASELINE:                   x2006.STVerticalAlignRun.BASELINE,

    ALIGN_LEFT:                     x2006.STJc.LEFT,
    ALIGN_RIGHT:                    x2006.STJc.RIGHT,
    ALIGN_JUSTIFY:                  x2006.STJc.BOTH,
    ALIGN_CENTER:                   x2006.STJc.CENTER,

    V_ALIGN_AUTO:                   x2006.STTextAlignment.AUTO,
    V_ALIGN_BASELINE:               x2006.STTextAlignment.BASELINE,
    V_ALIGN_BOTTOM:                 x2006.STTextAlignment.BOTTOM,
    V_ALIGN_CENTER:                 x2006.STTextAlignment.CENTER,
    V_ALIGN_TOP:                    x2006.STTextAlignment.TOP,

    TEXT_DIR_LR_TB:                 x2006.STTextDirection.LR_TB,
    TEXT_DIR_TB_RL:                 x2006.STTextDirection.TB_RL,
    TEXT_DIR_BT_LR:                 x2006.STTextDirection.BT_LR,
    TEXT_DIR_LR_TB_V:               x2006.STTextDirection.LR_TB_V,
    TEXT_DIR_TB_RL_V:               x2006.STTextDirection.TB_RL_V,
    TEXT_DIR_TB_LR_V:               x2006.STTextDirection.TB_LR_V,

    UL_DASH:                        x2006.STUnderline.DASH,
    UL_DASH_DOT_DOT_HEAVY:          x2006.STUnderline.DASH_DOT_DOT_HEAVY,
    UL_DASH_DOT_HEAVY:              x2006.STUnderline.DASH_DOT_HEAVY,
    UL_DASH_LONG:                   x2006.STUnderline.DASH_LONG,
    UL_DASH_LONG_HEAVY:             x2006.STUnderline.DASH_LONG_HEAVY,
    UL_DASHED_HEAVY:                x2006.STUnderline.DASHED_HEAVY,
    UL_DOT_DASH:                    x2006.STUnderline.DOT_DASH,
    UL_DOT_DOT_DASH:                x2006.STUnderline.DOT_DOT_DASH,
    UL_DOTTED:                      x2006.STUnderline.DOTTED,
    UL_DOTTED_HEAVY:                x2006.STUnderline.DOTTED_HEAVY,
    UL_DOUBLE:                      x2006.STUnderline.DOUBLE,
    UL_NONE:                        x2006.STUnderline.NONE,
    UL_SINGLE:                      x2006.STUnderline.SINGLE,
    UL_THICK:                       x2006.STUnderline.THICK,
    UL_WAVE:                        x2006.STUnderline.WAVE,
    UL_WAVY_DOUBLE:                 x2006.STUnderline.WAVY_DOUBLE,
    UL_WAVY_HEAVY:                  x2006.STUnderline.WAVY_HEAVY,
    UL_WORDS:                       x2006.STUnderline.WORDS,

    HL_BLACK:                       x2006.STHighlightColor.BLACK,
    HL_BLUE:                        x2006.STHighlightColor.BLUE,
    HL_CYAN:                        x2006.STHighlightColor.CYAN,
    HL_GREEN:                       x2006.STHighlightColor.GREEN,
    HL_MAGENTA:                     x2006.STHighlightColor.MAGENTA,
    HL_RED:                         x2006.STHighlightColor.RED,
    HL_YELLOW:                      x2006.STHighlightColor.YELLOW,
    HL_WHITE:                       x2006.STHighlightColor.WHITE,
    HL_DARK_BLUE:                   x2006.STHighlightColor.DARK_BLUE,
    HL_DARK_CYAN:                   x2006.STHighlightColor.DARK_CYAN,
    HL_DARK_GREEN:                  x2006.STHighlightColor.DARK_GREEN,
    HL_DARK_MAGENTA:                x2006.STHighlightColor.DARK_MAGENTA,
    HL_DARK_RED:                    x2006.STHighlightColor.DARK_RED,
    HL_DARK_YELLOW:                 x2006.STHighlightColor.DARK_YELLOW,
    HL_DARK_GRAY:                   x2006.STHighlightColor.DARK_GRAY,
    HL_LIGHT_GRAY:                  x2006.STHighlightColor.LIGHT_GRAY,
    HL_NONE:                        x2006.STHighlightColor.NONE,

    BREAK_COLUMN:                   x2006.STBrType.COLUMN,
    BREAK_PAGE:                     x2006.STBrType.PAGE,
    BREAK_TEXT_WRAPPING:            x2006.STBrType.TEXT_WRAPPING,

    BREAK_ALL:                      x2006.STBrClear.ALL,
    BREAK_LEFT:                     x2006.STBrClear.LEFT,
    BREAK_NONE:                     x2006.STBrClear.NONE,
    BREAK_RIGHT:                    x2006.STBrClear.RIGHT,

    LN_SPACE_AUTO:                  x2006.STLineSpacingRule.AUTO,
    LN_SPACE_EXACT:                 x2006.STLineSpacingRule.EXACT,
    LN_SPACE_AT_LEAST:              x2006.STLineSpacingRule.AT_LEAST,

    NUMFMT_DECIMAL:                 x2006.STNumberFormat.DECIMAL,
    NUMFMT_UPPER_ROMAN:             x2006.STNumberFormat.UPPER_ROMAN,
    NUMFMT_LOWER_ROMAN:             x2006.STNumberFormat.LOWER_ROMAN,
    NUMFMT_UPPER_LETTER:            x2006.STNumberFormat.UPPER_LETTER,
    NUMFMT_LOWER_LETTER:            x2006.STNumberFormat.LOWER_LETTER,
    NUMFMT_BULLET:                  x2006.STNumberFormat.BULLET,

    MULTI_LEVEL_TYPE_SINGLE:        x2006.STMultiLevelType.SINGLE_LEVEL,
    MULTI_LEVEL_TYPE_MULTI:         x2006.STMultiLevelType.MULTILEVEL,
    MULTI_LEVEL_TYPE_HYBRID:        x2006.STMultiLevelType.HYBRID_MULTILEVEL,

    HDR_FTR_DEFAULT:                x2006.STHdrFtr.DEFAULT,
    HDR_FTR_EVEN:                   x2006.STHdrFtr.EVEN,
    HDR_FTR_FIRST:                  x2006.STHdrFtr.FIRST,

    SM_NEXT_PAGE:                   x2006.STSectionMark.NEXT_PAGE,
    SM_NEXT_COLUMN:                 x2006.STSectionMark.NEXT_COLUMN,
    SM_CONTINUOUS:                  x2006.STSectionMark.CONTINUOUS,
    SM_EVEN_PAGE:                   x2006.STSectionMark.EVEN_PAGE,
    SM_ODD_PAGE:                    x2006.STSectionMark.ODD_PAGE,

    BORDER_SINGLE:                  x2006.STBorder.SINGLE,
    BORDER_THICK:                   x2006.STBorder.THICK,
    BORDER_DOUBLE:                  x2006.STBorder.DOUBLE,
    BORDER_DOTTED:                  x2006.STBorder.DOTTED,
    BORDER_DASHED:                  x2006.STBorder.DASHED,
    BORDER_DOT_DASH:                x2006.STBorder.DOT_DASH,

    TBL_LAYOUT_AUTOFIT:             x2006.STTblLayoutType.AUTOFIT,
    TBL_LAYOUT_FIXED:               x2006.STTblLayoutType.FIXED,

    TBL_VALIGN_TOP:                 x2006.STVerticalJc.TOP,
    TBL_VALIGN_BOTTOM:              x2006.STVerticalJc.BOTTOM,
    TBL_VALIGN_CENTER:              x2006.STVerticalJc.CENTER,
    TBL_VALIGN_BOTH:                x2006.STVerticalJc.BOTH,

    TBLW_PCT:                       x2006.STTblWidth.PCT,
    TBLW_DXA:                       x2006.STTblWidth.DXA,

    FLD_PAGE:                       "PAGE",
    FLD_PAGES:                      "PAGES",
    FLD_FILENAME:                   "FILENAME",
    FLD_DATE:                       "DATE",
    FLD_TIME:                       "TIME",
    FLD_SECTION:                    "SECTION",
    FLD_SECTIONPAGES:               "SECTIONPAGES",              

    STYLE_TYPE_PAR:                 x2006.STStyleType.PARAGRAPH,
    STYLE_TYPE_CHAR:                x2006.STStyleType.CHARACTER,
    STYLE_TYPE_NUM:                 x2006.STStyleType.NUMBERING,
    STYLE_TYPE_TBL:                 x2006.STStyleType.TABLE,

    PAGE_ORIENT_PORTRAIT:           x2006.STPageOrientation.PORTRAIT,
    PAGE_ORIENT_LANDSCAPE:          x2006.STPageOrientation.LANDSCAPE,
    PAGE_SIZE_A4:                   [11900,16840],
    PAGE_SIZE_A3:                   [16840,23800],
    PAGE_SIZE_DEFAULT:              [11900,16840],

    FILE_TYPE_PNG:                  "png",
    FILE_TYPE_JPEG:                 "jpeg",
    FILE_TYPE_EMF:                  "emf",

    FILE_TYPE_DOCX:                 "docx",
    FILE_TYPE_XLSX:                 "xlsx",
    FILE_TYPE_PPTX:                 "pptx"
};
```
