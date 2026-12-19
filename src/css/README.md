# CSS served with immutable caching (versioned filenames)
These css files don't change often. Therefore, they're served with headers instructing immutable caching (for one year. See `/docs/_headers`.). This requires versioned filenames (style.v1a.css) so the cache can be busted if/when the css changes.

The versioned filename is actually an alias (a symbolic link, `ln -s style.css style.v1b.css`) to the un-versioned filename which contains the permanent source edited over time. When the .css source is edited, 1) create a new alias to access the file through a new version number. 2) change the link in the HTML `<head>` to refer to that new filename to tell browsers to retrieve the new .css if they're caching the prior version.

Important: these versioned symlinks must be created in `/docs/css`. They're only created here (in `/src/css`) so that browsing the source html works.

Also: remember to add the new version filename to Security > Security Rules > Whitelist. That whitelist (and blocking rules) is discussed in the file `/docs/.htaccess`.

## Minimization
The min.sh script should be executed against styles.css &amp; files.css, and not the versioned aliases. The script will only put the minimized .css file in `/docs/css`. It won't create the alias to access it with a versioned filename.

## Prior version
There's no reason to keep prior (versioned) aliases. It's more straightforward to update all the html files to link to the new version. But, it doesn't hurt to keep the old versioned alias for awhile.

Keeping the old alias makes it possible to *not* update all the HTML files at once. But, that's not optimal. (New visitors to pages still referring to the old version will get the new css because the old versioned alias points to the same .css file as the new-version alias. Whenever the html is changed to refer to the new-versioned filename, they're retrieve it again. Previous visitors caching the old version won't get it until the html is changed.). 
