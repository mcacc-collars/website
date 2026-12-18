# CSS is served with immutable caching (versioned filenames)
These css files are served with headers instructing immutable caching (for one year). This requires the html files link to versioned filenames (name.v1a.css).

The style.css & files.css files are *the* permanent source to be edited over time. Whenever edits are made, 1) create an alias to access the file through a new version number (`ln -s style.css style.v1b.css`). 2) change the link in the HTML to refer to that new versioned filename (alias).

These versioned symlinks must be created in the `/docs/css` directory too.

## Minimization
The min.sh script should be executed against styles.css &amp; files.css, and not the versioned aliases. The script will only put the minimized .css file in `/docs/css`. It won't create the alias.

## Prior version
It's more straightforward to update all the html files to link to the new version (everything working the same way). In that case, the older alias (version) isn't needed. But, it doesn't hurt to keep it around for awhile.

Keeping the old symlink makes it possible *not* to update all the HTML files at once. New visits to a page (which still refers to the prior version) will get the new version. (I.e., the old alias refers to the .css file which is updated.).

 
