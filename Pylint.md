# Pylint
Pylint is a tool used to find errors in code.  When you run pylint, it will give your code a rating out of 10, and give you line by line where there are mistakes or places to make improvements.

First make sure that the branch you are in is up to date by doing a git pull, then run pylint using:   

`$Pylint mydocument.py`

Pylint will run automatically when you git push, and it should only successfully push when the code has a score of 7/10 or above.  Github will send you an email that if you follow the links, it will lead you to a page that rates your code and shows your mistakes.

Most of the issues that Pylint finds are more "superficial" so here are some things to look out for that will make Pylint downgrade your code (There are many more but mostly self-explanatory):

- Must conform to snake-case-naming style
      A space is replaced by an underscore and the first letter of each word is written in lower case
- Trailing white space 
      Delete extra space bars at the end of a line of code
- Line too long
      Keep your lines under 100 characters

