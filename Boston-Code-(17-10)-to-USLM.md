## Converting Boston's Code (Chapter 17, Section 10) to USLM Format

* First step: Made level decisions. Boston's Code goes Chapter -> Section -> Subsection. However, USLM defines subsection to be paragraphs that are numbered with lowercase letters. So we made the decision to use different levels. The levels we decided upon were: Title -> Chapter -> Section.

* Each level contains numbering and heading. Ex. <num>17-10.1</num>, <heading>Definitions.</heading>

* The body is primarily contained in <text> tags. 

* We use <sourceCredit> to mark the line inside the parenthesis at the end of each section. 

* Editorial Decision: Current Boston Code is inconsistently formatted. Example: 17-10.3 uses lower case letters, then roman numerals, whereas 17-10.5 uses lower case letters then standard numerals. So we decided use lower case then roman numerals. 