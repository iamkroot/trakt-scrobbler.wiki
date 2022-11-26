* By default, we rely on the file path for extracting media details like title, episode, etc.
	* Caveat: For Plex, we use its library metadata instead of using the path.
* But the path might not always contain all the required info. Or in the case of streaming videos, the URL might be garbled.
* The scrobbler provides multiple ways to modify the media info extraction logic.

## `remap_rules.toml`
### Simple ID change
* In the simplest case, the app might have mis-identified a show/movie based on the title.
* You may find that the app is scrobbling the wrong show/movie, or that it gave a `404 Not Found`, or `Trakt search yielded no results` in the log file.
* The fix is to manually specify the desired show/movie ID.
* To do so, you need to open `remap_rules.toml` in a file editor and specify the Trakt ID of the media you want (see [File format](#file-format) to know where to place this.)
* How to find the Trakt ID? Simply open the media page on trakt.tv and get the last part of the webpage url.

#### Example
* Suppose you want to scrobble the new [Mulan](https://trakt.tv/movies/mulan-2020) live-action movie instead of the older [animated version](https://trakt.tv/movies/mulan-1998).
* By default, if there is no year present in the file path (like: `D:\Movies\Mulan.mkv`), Trakt search will return the animated version first, and we will pick that. The app has no way of distinguishing between the two versions.
* You can specify the following to override the movie (see [File format](#file-format) to know where to place this)-
```toml
[[rules]]
# specify which media you want to override
match.title = "Mulan"

# now, specify the override
type = "movie"
id.trakt_slug = "mulan-2020" # (got the slug from url)
```

* Alternatively, we could have also used the full path to match instead of the title.
	* note that the separator should have forward slashes (`/` instead of `\`), even on Windows.
```toml
match.path = "D:/Movies/Mulan.mkv"
```

### Advanced remapping
* We also support cases when you need to change the episode/season numbers, or any other arbitrary information. See [schema](#schema)

### File format
* This is a file in [TOML format](https://toml.io/).
* It should be placed under the app's data directory, next to the `config.yaml` file. See [Where is the log file/other data stored?](https://github.com/iamkroot/trakt-scrobbler/wiki/FAQs#where-is-the-log-fileother-data-stored)

#### schema
```
there should be a toplevel key "rules", which is a list of the following-
[match]
  - one or more of path, title, season, episode, year
  - path should be valid a Python regex pattern
    - you can also capture substrings using "(?P<name>pattern)" syntax. These will override the default-extracted values from guessit.
  - season, episode, year support ranges.
      - For instance, 'season: "1:3,5"' will match any season in {1,2,3,5}
  - if needed, we can add a "fuzzy-title" in the future to do edit-distance based matching
  - specifying multiple fields means all of them should match.
[type]
  - one of "episode" or "movie"
[id]
  - one of trakt_slug, trakt_id, or title (to select top result)
  - can use placeholders for extracted values like "{episode}", "{title}", "{year}", etc.
     - the placeholder names should match the extracted guessit keys or regex capture group names
  - "title" can contain an optional year inside parentheses. Eg: "The Man from Earth (2007)"
[season]
  - optional. If not provided, the extracted value from path/regex will be used.
  - any number starting from 0
  - 0 corresponds to "Specials" season on Trakt
[episode_delta]
  - optional. Default is 0
  - any integer (positive or negative)
  - will be added to the episode number extracted from path/regex
```

### Sample usecases
1. Incorrect ID (explained above)
  ```toml
  [[rules]]
  # specify which media you want to override
  match.title = "Mulan"

  # now, specify the override
  type = "movie"
  id.trakt_slug = "mulan-2020" # (got the slug from url)
  ```

2. Playing some file from youtube-
  ```toml
  [[rules]]
  match.path = "https://www\\.youtube\\.com/watch\\?v=eJ3RzGoQC4s"
  id.trakt_slug = "the-century-of-the-self"
  type = "episode"

  season = 1
  episode = "1:4"
  ```
  * The video at the URL in `match.path` contains all 4 episodes for the documentary "The Century of the Self".
    * We can capture this by specifying `episode = "1:4"`
  * Note that `match.path` is a regex pattern, so it _needs_ to escape [regex meta characters](https://docs.python.org/3/howto/regex.html#matching-characters)
  * This will not work unless we also have `https://www.youtube.com/watch?v=eJ3RzGoQC4s` added to `fileinfo.whitelist` section in the config.
    * `trakts config set --add fileinfo.whitelist "https://www.youtube.com/watch?v=eJ3RzGoQC4s"`
    * Note that the path whitelist entry in _not_ a regex- no need to escape any character.

3. Some complex matching
  * See [#214](https://github.com/iamkroot/trakt-scrobbler/pull/214#issuecomment-1272374298) for a large example.

## Custom Regexes

* See [`include_regexes`](https://github.com/iamkroot/trakt-scrobbler/wiki/Configuration#include_regexes)
