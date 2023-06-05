# Language checking process

This is what LanguageTool does when it analyzes a text for errors:

 - The text is split into sentences
 - Each sentence is split into words
 - Each word is assigned its part-of-speech tag(s) (e.g. cars = plural noun, talked = simple past verb)
 - The analyzed text is then matched against the built-in Java rules and against the rules loaded from the grammar.xml file

The most important thing you need to keep in mind is that LanguageTool’s rules describe what errors look like, not what correct sentences look like (this is the opposite of how you learn a new language).