# Source html, css & js files (not minified)
This directory contains the website's source .html, .css & .js files. These files end up "minified" in `/docs` after editing (which Cloudflare Workers & Github Pages[1] use as the source for static hosting).

## HTML base element
The source .html files contain an `<base href="">` element which causes the browser to display images from `/docs`. This lets you edit these source files and view them in your browser as if they were in the site's directory. (But, if you click links to another page, you'll then be in `/docs`. Clicking internal links like the table of contents won't work either. If you want to click those to test that they land where expected, you'll need to comment out `<base`, or browse the `/docs` version.).

The base element is placed _after_ the css & java files are loaded. This allows those source files to be edited & tested from `/src` too. When the source file is minified, the base element is removed (the html files in `/docs` load _everything_ from `/docs`. This `/src` directory is only used for editing & viewing the un-minified source.). Note: placing the base element after the js & css isn't valid html (but, it's removed when the html is minified for actual use).

Remember: when viewing one of these .html files in your browser (to see how the edits render), if you follow a link to another page, that page will load from `/docs` (that's important to remember. If you were editing & testing the css or js source files. Those changes won't apply unless the page is loaded from `/src`.).

## CSS & JS versioning (cache busting)
The css & js files shouldn't change much anymore. Therefore, they're served (from `/docs`) with immutable caching for one year (see `/docs/_headers`). If these source files are edited, the cache must be busted so a new copy will be retrieved. This is done with a version number in the filename. That filename is just an alias (a symbolic link: `ln -s source-file link-name`). The css & js source directories contain a readme with more information.

## Minification
I use [tdewolff's minify](https://github.com/tdewolff/minify/) command. Run the `min.sh` script (from this project's root directory). It will display more information about how to use it.

Note: for html files, I use minify's `--html-keep-document-tags`. Without it, the inline `<script>` element loses its context at the start of `<body>`. That causes problems for darkmode (see the comments in that .js file.). I also use `--html-keep-quotes` because I worry unquoted attr values might be too minified, cause a problem.

### Inline script (CSP hash)
Important: the inline `<script>` is made csp safe (Content Security Policy) with a sha256 hash in `/docs/_headers`. The minify script will alert if that changes. If it changes, you **must** change the hash value in `/docs/_headers` (and in the `min.sh` script). Then re-run `min.sh`. (That script leaves a .TMP file in `/docs/` which you can simply rename into .html. Or, just re-run the script after changing the hash value inside it. The script will cleanup what was left undone.).

If the hash changes, darkmode will stop working. See your browser's "console" for the error. **Always** use `min.sh` to create the .html files in `/docs`. The hash value in `min.sh` and `/docs/_headers` **must be the same.** 

FWIW: If there were inline style (`<style>` or `style=`), that would need a hash too. Instead, page-specific style is moved to `/css/styles.css` (scoped to the specific page using body#id). The only reason inline `<script>` exists is because darkmode can flash on page load without that processing done there (in the HTML when it loads).

--
[1] By convention, GitHub Pages uses `/docs` as the home directory. Cloudflare Workers uses `/dist` by convention. I would like to use that (it's more semantic about the directory's purpose). But, then a custom workflow has to be used on Github Pages. It seems easier to tell Cloudflare Workers to use "/docs" in `/wrangler.jsonc`.

