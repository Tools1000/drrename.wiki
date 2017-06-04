# Regex Replace

Replaces some part of the file name by using regular expressions.

## Global Regex Replace



## Local Regex Replace

It is possible to narrow down the part of the filename that is replaced by using curved `()` brackets.

Here, the regex `.+(_.+)` is used to match the last, long hash-string at the end of the filename. The replacement string is empty ``, therefore the match will just be deleted.

**The full regex is matched, but only the string in brackets is replaced!**

![alt text](screenshots/rename-regex-01.png)
![alt text](screenshots/rename-regex-03.png)