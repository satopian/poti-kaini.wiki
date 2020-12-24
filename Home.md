# Welcome to the POTI-board-Kai NI wiki

I'm trying to translate for someone who doesn't understand Japanese sentences.

## config.php

### The setting items in config.php have been reclassified (v2.22.0)

Classified into;

1. First setting
2. Items that may need to be changed
3. Advanced Setting
4. Advanced Setting for OEKAKI
5. Compatibility mode
6. Trouble shooting

It is recommended that you do not change anything other than (1.) and (2.) if there is no problem.  
The place to set permissions is classified as (6.).
Again, if you're not having problems, you don't need to change it.  
Since the error log setting of picpost.php is a setting item for developers, we moved it to potiboard.php.

### Need to update config.php?

No, even if config.php is new, existing users often don't need to change to the new config.php.  
When adding a new setting item, only the person who wants to change it needs to do.  
If you have config.php already set, it will work as it is.

## FAQ

- I updated the php file, but the display doesn't change.
  - This is because the html file is not updated. Try writing an update in admin mode. Or, post anything. The html files will be updated when there is any post.
- The text of the file is one line!
  - Since the line feed code is "LF", it may be displayed in one line with old windows software. Please use an editor that supports "LF".
- I can't download from Github.
  - Try using guest mode as your browser extension may be in the way. Or, don't use IE.
- NIHONGO! I don't understand Japanese!
  - That's why I'm making a wiki.

I don't know what to write here as I don't have many questions other than these.
