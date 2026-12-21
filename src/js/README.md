# JS served with immutable caching (versioned filename)
This js file doesn't change often. Therefore, it's served with headers instructing immutable caching (for one year. See `docs/_headers`.). This requires a versioned filename (`darkmode.v1a.js`) so the cache can be busted if/when the js changes.

This is exactly the same topic as css filenaming. See the README in `src/css/` for more information.


