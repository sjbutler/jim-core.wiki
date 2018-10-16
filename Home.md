# jim-core
jim-core is a small library that implements functionality to extract identifier names from Java source code. The name derives from the library providing the core functionality of a monolithic and unwieldy research prototype named jim - for Java Identifier Miner. 


## Known Issues
1. **File encoding**. jim-core uses ANTLR to generate the lexer and parser used for Java. ANTLR converts input files to UTF-8 before passing the content to the lexer. The majority of the this is not problematic. However, there have been some occasions where files have been labelled with the incorrect encoding in the file system and errors occur when they are converted to UTF-8. Observed cases have been with UTF-8 files that have been wrongly labelled as ISO-8859 or Latin-1 encoded. In these cases vowels with diaeresis (umlauts) and the German eszet character are incorrectly encoded. Before reporting errors, please check that the file encoding is correct. 
 
