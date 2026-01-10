# Media Info Extraction (WIP)
This describes how you can configure the extraction of media properties such as Title, Season, Episode, Year, etc. from your media player.

## From paths (recommended)
* For a media file located at some path like `D:\Media\My Movies\Shaun of the Dead.mkv`, we can extract the file name and consider it to be the title.

## From media title
* Sometimes you don't have control over the file path, especially when you want to play the file from a Remote URL.
* We can use the media title embedded inside the app, ...

### Config
* `whitelist`: List of file paths/remote urls that are allowed. Extraction happens from file name/path, using regexes or guessit.
* `title_whitelist`: 
```yaml
title_whitelist:
    'https://www.youtube.com':
        allowed_titles:
        - The Sketch Show
        extract_regexes:
            movie:
        exclude_patterns:
    	- 'adff.*'
    https://*.seedr.cc:
title_extract_regexes:
    movie:
```

### Algo:
1. Get file path and media title from player
2. If file path matches any entry in `title_whitelist`:
3. 		Extract info from title, using `extract_regexes` if present, or fall back to `guessit`
4.		If whitelist entry has non-empty `allowed_titles`:
5.			Do a fuzzy search for extracted title in this list.
6.		If all required info present:
7.			Return info
8. If file path matches any entry in `whitelist`: (should be renamed to path_whitelist?)
9.		