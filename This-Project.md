For my project I will create a static analysis tool that can scan Java source files and find potential deadlocks. My plan of attack is as follows.

## 1. Detect code blocks ##
The first task is to find coding blocks (i.e. code between `{` and `}`. This will define what's inside a class, method, `synchronized` block, etc.

 