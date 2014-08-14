Most of the functions are self-explanatory, but here's a basic overview.

* [mal.js](#mal)
 * [search](#mal-search)
 * [verify](#mal-verify)
 * [update](#mal-update)

## <a name="mal">mal.js</a>

#### <a name="mal-search">search(query, username, password, callback)</a>
Queries the MAL database to search for the string `query`.  The official API requires that each GET request, even a search, provide a user's `username` and `password`.  `callback(error, data)` is called when the search is finished, regardless of success.

#### <a name="mal-verify">verify(username, password, callback)</a>
Verifies the given MAL `username` and `password`.  `callback(error, data)` is called when the search is finished, regardless of success.  Currently, we're returning the raw XML through the `data` parameter, but we plan to parse this for you in the future - stay tuned!

#### <a name="mal-update">update(id, episode, username, password, callback)</a>
Updates a user's anime list. Using the user's `username` and `password`, the show with of MAL id or slug `id` is set to episode `episode`.  `callback(error, data)` is called when the search is finished, regardless of success.