A goal here is to maintain a [RESTful API](https://restfulapi.net/)

* **/** - serve all albums, artists, and genres
* **/base** - serve list of album directories (index keys)

Facet selectors

* **/artist/&lt;artist&gt;** - serve albums with selected artist
* **/genre/&lt;genre&gt;** - serve albums with selected genre
* **/year/&lt;year&gt;** - serve albums with selected year
* **/format/&lt;format&gt;** - serve albums with selected format (MP3, MP4, FLAC, etc.)

Album, track selectors

* **/random** - serve random album
* **/album/&lt;alkey&gt;** - serve audio player with selected album
* **/track/&lt;num&gt;/&lt;alkey&gt;** - serve audio player with selected track from selected album
