Most of the functions are self-explanatory, but here's a detailed overview.

# Table of Contents
* [mal](#mal)
 * [search](#mal-search)
 * [verify](#mal-verify)
 * [update](#mal-update)
* [hummingbird](#hb)
 * [search](#hb-search)
 * [searchTopResult](#hb-searchTop)
 * [authenticate](#hb-auth)
 * [update](#hb-update)
* [parser](#parser)
 * [cleanFilename](#parser-clean)
 * [getEpisodeNumber](#parser-ep)
 * [getTitle](#parser-title)
 * [querify](#parser-querify)

***

# <a name="mal">mal</a>

#### <a name="mal-search">search(query, username, password, callback)</a>
Queries the MAL database to search for the string `query`.  The official API requires that each GET request, even a search, provide a user's `username` and `password`.  `callback(error, data)` is called when the search is finished, regardless of success.

#### <a name="mal-verify">verify(username, password, callback)</a>
Verifies the given MAL `username` and `password`.  `callback(error, data)` is called when the search is finished, regardless of success.  Currently, we're returning the raw XML through the `data` parameter, but we plan to parse this for you in the future - stay tuned!

#### <a name="mal-update">update(id, episode, username, password, callback)</a>
Updates a user's anime list. Using the user's `username` and `password`, the show with of MAL id or slug `id` is set to episode `episode`.  `callback(error, data)` is called when the search is finished, regardless of success.

***

# <a name="hb">hummingbird</a>

#### <a name="hb-search" >search(query, callback)</a>
Performs a search of `query` in the Hummingbird anime database.  `callback(error, data)` is called when the search is finished, regardless of success. `data` is an array of JavaScript objects.  Each object has the data fields below:

```JavaScript
{ 
  id: 8026,
  slug: 'barakamon',
  status: 'Currently Airing',
  url: 'http://hummingbird.me/anime/barakamon',
  title: 'Barakamon',
  alternate_title: '',
  episode_count: 12,
  cover_image: 'http://static.hummingbird.me/anime/poster_images/000/008/026/large/621973.png?1383538508',
  synopsis: 'As a punishment for punching a famous Calligrapher...',
  show_type: 'TV' 
}
```

So, for example the top result's title can be retrieved with `data[0].title`, which will yield `'Barakamon'`.

#### <a name="hb-searchTop">searchTopResult(query, callback)</a>
Same function as above - searches for `query` - but just returns the top result as a JavaScript object in the callback.  `callback(error, data)` is called when the search is finished, regardless of success.  See [above](#hb-search) for the object's fields and how to access them.

#### <a name="hb-auth">authenticate(emailOrUsername, password, callback)</a>
Gets the user's authentication token, using the `password` and either the username or email in `emailOrUsername`.  `callback(error, data)` is called when the search is finished, regardless of success.  `data` contains the user's authentication token as a string.

#### <a name="hb-update">update(token, id, episode, callback)</a>
Updates the user's Hummingbird list.  Requires the authentication token `token` returned through [authenticate()](#hb-auth), the `id` which can be either the Hummingbird id or slug, and the `episode` number.  `callback(error, data)` is called when the search is finished, regardless of success.  `data` is a JavaScript object of the following format:

```JavaScript
{ 
  id: 6312103,
  episodes_watched: 1,
  last_watched: '2014-08-13T05:25:58.035Z',
  updated_at: '2014-08-13T05:25:58.035Z',
  rewatched_times: 0,
  notes: '',
  notes_present: false,
  status: 'currently-watching',
  private: false,
  rewatching: false,
  anime: { 
     id: 13,
     slug: 'prince-of-tennis',
     status: 'Finished Airing',
     url: 'http://hummingbird.me/anime/prince-of-tennis',
     title: 'Prince of Tennis',
     alternate_title: null,
     episode_count: 178,
     cover_image: 'http://static.hummingbird.me/anime/poster_images/000/000/013/large/13.jpg?1383475928',
     synopsis: 'Echizen Ryoma is a young tennis prodigy...',
     show_type: 'TV' 
  },
  rating: { 
    type: 'simple', 
    value: null 
  } 
}
```

***

# <a name="parser">parser</a>

#### <a name="parser-clean">cleanFilename(name)</a>
Cleans the file name `name`.  In a nutshell, it leaves behind only the anime title and the episode number (as the last number).  The cleaned file name is returned.

```JavaScript
cleanedFilename('[UTW-Mazui]_Toaru_Majutsu_no_Index_II_-_23v3_[720p][0A6309A4].mkv');

>> 'Toaru Majutsu no Index II 23'
```

#### <a name="parser-ep">getEpisodeNumber(name)</a>
For use in conjunction with [cleanFilename()](#parser-clean).  Pass the cleaned name in as `name`, and this function will return the episode number.

```JavaScript
getEpisodeNumber('Toaru Majutsu no Index II 23');

>> 23
```

#### <a name="parser-title">getTitle(name)</a>
For use in conjunction with [cleanFilename()](#parser-clean).  Pass the cleaned name in as `name`, and this function will return the show title.

```JavaScript
getTitle('Toaru Majutsu no Index II 23');

>> 'Toaru Majutsu no Index II'
```

#### <a name="parser-querify">querify(name)</a>
Turns a string `name` into a query string by replacing whitespace with pluses '+'.  This function probably needs more work to escape non-URL safe characters.

```JavaScript
querify('Toaru Majutsu no Index II');

>> 'Toaru+Majutsu+no+Index+II'
```