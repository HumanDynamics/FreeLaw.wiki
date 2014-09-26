While creating and evaluating example USLM markup of the Boston municipal and Uniform laws Shreyash and I discussed how best to simplify the USLM vocabulary to make it more usable and understandable.  Shreyash indicated that the four most important tags applicable to "black letter law" (the actual substantive law, not the notes or procedural content) seem to be:

* Heading
* Level
* Num
* Text

We went through the entire documentation of USLM (using their USLM User Guide) and re-confirmed his insight.  While there are many other tags and processes of importance, the irreducible subset appear to be the above four.  

My own goal is for all people - even those in middle school - to be able to read and understand at least simple version of the actual law in it's machine readable and human readable forms.  It is important to express the four key elements in the simplest possible manner that still retains their functionality. To accomplish this goal, the following syntax is proposed:

Level should be used for ALL situation that express a hierarchical position of text such as title, chapter, section, subsection, item, text, etc, etc, etc.  Jurisdictions vary widely on this and there is demonstrably no clear or satisfactorily achievable single formulation of these ambiguous and somewhat interchangeable words.  More to the point, determining the final use of each of these words is not needed to achieve the functional goal of expressing levels of text. 

Header is necessary and must be machinably expressed but can be an attribute of Level and does not require it's tag.

Text needs to be a tag.  Number however can be an attribute. 