A source editor has been implemented for a significant subset of the functional language [Helium](http://www.cs.uu.nl/helium/), which is a Haskell dialect designed for education. In order to provide type information during editing, the editor is integrated with the Helium type checker. Not counting the Helium compiler, the editor is written in about 1800 lines of code.

<center>[<img src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/HeliumMainWindow.png" alt="HeliumMainWindow.png" width='400' />](https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/HeliumMainWindow.png)</center><br/>

In the screenshot (click to enlarge), we see an editable view of a program source, with the focus the expression `x+1` in the definition of `f`. The right-hand side of `large` has been hidden and may be expanded by clicking on the dots. The definition of `f` shows that program constructs may have a graphical presentation.

The type signatures for the top-level declarations have been automatically derived, and furthermore, the editor provides type information for local expressions as well. At the top of the window we see the type for the expression focused on (if it has a type). At the bottom, the variables that are in scope at the focus are listed together with their types.

To the right of each type signature is a comment that shows the value of the declared identifier. The value changes dynamically when the source is being edited. Although not very useful in a source editor, since most declarations are functions, these computations provide an example of spreadsheet-like behavior; parts of the document that represent computations are interpreted dynamically, and the results are displayed in the presentation.

##### Mixed document- and presentation-oriented editing

Expressions can be edited structurally (or document-oriented) based on the Helium abstract syntax. Below is an example that shows how structure editing facilitates editing a list. When the `3*5` element is cut, the comma to the right of it automatically disappears. When the element is pasted at the end, a comma appears at the left.

<TABLE BORDER="0"> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/beforeDocCut.png" alt="beforeDocCut.png" />&nbsp;&nbsp;&nbsp;&nbsp;</TD> <TD> </TD> </TR> <TR> <TD></TD> <TD>=> {document cut}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterDocCut.png" alt="afterDocCut.png" /></TD> </TR> <TR> <TD></TD><TD>=> {document paste at beginning of list}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterDocPaste.png" alt="afterDocPaste.png" /> </TD> <TD></TD> </TR> </TABLE><br/>

The editor also supports structure building with placeholders. By selecting constructs from a menu, an expression may be constructed:

<TABLE BORDER="0"> <TR> <TD><img border="1" align="center"src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterDocPaste.png" alt="afterDocPaste.png" />&nbsp;&nbsp;&nbsp;&nbsp;</TD> </TR> <TR> <TD></TD><TD> => {insert <tt>DivExp</tt>}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterDocInsertDiv.png" alt="afterDocInsertDiv.png" /></TD> </TR> <TR> <TD></TD><TD>=> {insert <tt>PowerExp</tt>}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterDocInsertPower.png" alt="afterDocInsertPower.png" /> </TD> <TD></TD> </TR> </TABLE><br/>

Similar structure editing is supported by conventional syntax-directed editors, but Proxima has the advantage that the presentation can still be edited textually as well. Program fragments can be entered or modified textually without having to switch to a different view or mode. Below is a screenshot that shows a presentation-oriented cut operation. Although the selection that is cut does not make sense at document level, the cut is a valid edit operation at the presentation level.

<TABLE BORDER="0"> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/beforePresCut.png" alt="beforePresCut.png" />&nbsp;&nbsp;&nbsp;&nbsp;</TD></TR> <TR><TD></TD><TD> => {cut <tt>\*5, 1+</tt>}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterPresCut.png" alt="afterPresCut.png" /> </TD> <TD></TD> </TR> </TABLE><br/>

##### Type errors

The editor shows type errors by displaying an error message at the bottom and marking the location with a squiggly line in the source. This mechanism also works in the graphically presented parts of the program, as is shown by the screenshot fragment below.

<center><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/typeError.png" alt="typeError.png" /> </center><br/>

The Helium type compiler is an interesting candidate for integration with Proxima because it has a sophisticated type checker. Besides the location of the error, the type checker can provide additional information about the other parts of the program that contribute to the error. Such information would be hard to show on a command-line, but can be displayed in a clear way by highlighting the relevant parts of the source code.

##### Transformations on the document

A simple reduction engine can be applied to a term in the source. The screen-shots below show two steps in the reduction of the application `f 3`. First, the function `f` is replaced by its definition (see screenshot at the top of this page). Then, a beta-reduction step is performed, and the argument `3` is substituted for all free occurrences of `x` in the fraction. The process can be continued by reducing the mathematical operators until we get the final value `16`.

<TABLE BORDER="0"> <TR><TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/beforeReplaceByDef.png" alt="beforeReplaceByDef.png" />&nbsp;&nbsp;&nbsp;&nbsp;</TD></TR> <TR><TD></TD> <TD> => {replace <tt>f</tt> by definition}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterReplaceByDef.png" alt="afterReplaceByDef.png" /></TD></TR> <TR><TD></TD><TD>=> {reduce lambda expression}</TD> </TR> <TR><TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterBetaReduction.png" alt="afterBetaReduction.png" /> </TD> <TD></TD> </TR> </TABLE><br/>

The reduction engine is implemented by an attribute grammar of about 150 lines, which can be reduced further to about 100 lines once the underlying attribute-grammar system supports default attribute declarations.

#### Editing generated content

The evaluation layer has not been completely implemented yet, but nevertheless a few experimental evaluation-layer features have been implemented. The list of top-level identifiers at the top of of the editor window is similar to an editable table of contents. Editing a name in the list causes an update to the identifier in the corresponding declaration, and moving an identifier moves the declaration. The screenshot shows how editing `list` in the identifier list results in an update to the declaration of `list` as well.

<TABLE BORDER="0"> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/beforeEditIdent.png" alt="beforeEditIdent.png" />&nbsp;&nbsp;&nbsp;&nbsp;</TD></TR> <TR><TD></TD><TD> => {type '<tt>1</tt>'}</TD> </TR> <TR> <TD><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/afterEditIdent.png" alt="afterEditIdent.png" /></TD> </TR> </TABLE><br/>

##### Integration with slide show editor

Integrated with the Helium editor is a very basic slide editor in the style of Microsoft's PowerPoint. A slide presentation is a list of slides, each of which consists of a title and a list of items. An item can be either a string, a Helium expression, or a nested item list:

<center>[<img src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/slides.png" alt="slides.png" width='400' />](https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/slides.png)</center><br/>

The screenshot shows the slide editor for a slide presentation of two slides. An item list may choose from several display styles (bulleted, numbered, or enumerated with letters) and nested lists get a smaller font size. The entire slide editor is specified in about 200 lines of sheet code.

<center>[<img src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/slidesXML.png" alt="slidesXML.png" width='400' />](https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/slidesXML.png)</center><br/>

Because a WYSIWYG view is not always convenient, the editor also provides an XML source view, which is shown in below. The source view is only partially editable, but it is straightforward to turn it into a fully editable view.

The slide editor is fully integrated with the Helium editor: the list of slides is part of the program source, and, more interestingly, a slide may contain Helium code (which may again contain a list of slides, and so on). The Helium code may refer to declarations elsewhere in the source. Moreover, the edit functionality for Helium code in a slide is exactly the same as for code in the source editor. As an example, consider the slide below, in which a Helium expression refers to a non-existent identifier `increaze`.

<center><img border="1" src="https://github.com/Oblosys/Proxima/blob/master/wiki-attachments/Helium-Editor/slidesTypeError.png" alt="slidesTypeError.png" /></center>
