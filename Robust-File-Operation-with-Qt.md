## Why do we need robust file operations
Applications like VAPOR has a number of file operations. 
These operations could be specifying a data set to read, specifying an image file to write, and even taking in a path/file for a future use.
Unfortunately, file operations tend to have a good chance to fail. 
Thus, a good developer would take extra caution to make sure his file operations are robust.
Users then don't have the surprises such as "where is my saved image?"
 
## What could go wrong with a file operation
- If it's a read operation, then all of these steps can go wrong:
  - the specified file/directory does not exist;
  - the specified file/directory has a wrong type (e.g. user selects a file while you're expecting a directory, or vice versa);
  - the specified file/directory is not readable.
- If it's a write operation, then the following steps can go wrong:
  - the specified file/directory does not exist;
  - the specified file/directory has a wrong type (e.g. user selects a file while you're expecting a directory, or vice versa);
  - the specified file/directory is not writable.