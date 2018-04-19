## Why do we need robust file operations
Applications like VAPOR has a number of file operations. 
These operations could be specifying a data set to read, specifying an image file to write, and even taking in a path/file for a future use.
Unfortunately, file operations tend to have a good chance to fail. 
Thus, a good developer would take extra caution to make sure his file operations are robust.
Users then don't have the surprises such as "where is my saved image?"
 
## What could go wrong with a file operation