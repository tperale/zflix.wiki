* New trackers must be placed in the _src/trackers/_
* Into that class you must place a class with the same name of the class.
* That class must have three specific methods:

1. `def search_torrent(self, searchTerms):`

   To search trough the site and return a specific dictionary structered like this:
>  {"New website name": [{"link": "...",
>                         "title": "...",
>                         "size": "...",
>                         "seeds": "an int",
>                         "peers": "an int",
>                        },{"link": "...",
>                         "title": "...",
>                         "size": "...",
>                         "seeds": "an int",
>                         "peers": "an int"
>                        }, ....
>                       ]
>   }

2. `def get_torrent(self, pageLink):`

   Return the file wich will be saved in in a .torrent file.

3. `def get_magnet(self, pageLink):`

   Return a magnet link (magnet:...) 