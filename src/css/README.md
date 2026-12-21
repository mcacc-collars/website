# CSS served with immutable caching (versioned filenames)
These css files don't change often. Therefore, they're served with headers instructing immutable caching (for one year. See `docs/_headers`). This requires versioned filenames (`style.v1a.css`) so the cache can be busted if/when the css changes.

Before editing the .css file in `src/`: 1) copy the latest version to a new file (increment the version to `.v1b.`. 2) change the link in the HTML `<head>` to refer to that new filename.

## Minimization
The `min.sh` script executes against `style.css` & `files.css` - **not the versioned aliases.** These files change so infrequently that it hasn't been worth the time to improve the script to accept a version number (or prompt for it). It seems easier to create a symbolic link (`ln -s style.v1a.css style.css`). Run `min.sh`. Delete the link after the source has been minimized into `docs/css/`. (Or just rename the source file, and rename it back to the versioned name.).

Important: The minimized output file in `docs/css/` must be renamed to the versioned filename too.

## Whitelist
Remember to add the new versioned filename to Security > Security Rules > Whitelist (Cloudflare dashboard). That whitelist (and blocking rules) is discussed in the file `docs/.htaccess`. After deployment, visit the site & refresh your browser (or clear your browser cache). Make sure the new css is served.

If you forget to whitelist, you'll see 403 "forbidden" errors in your browser's F12 > Console.

## Prior version
I keep the prior version, and remove it eventually (when there's yet another version). Keeping the old version makes it possible to *not* update all the HTML files at once. But, I update all the html files to refer to the new version (even if the change affects only one page.).

I continue serving the prior version in case a browser has the prior HTML and requests the prior-version css. There's no hurry to remove the prior version css. It doesn't hurt to leave it. But, I like to update all the html files so the entire site's using the same css.)
