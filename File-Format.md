# File Format

* [Naming](#naming)
* [Show](#show)
* [Episode](#episode)
* [Movie](#movie)

## Naming
```
Media/
├───Movies/
│   └───Rogue One A Star Wars Story (2016)/
│       └───Rogue One A Star Wars Story (2016).mkv
│       └───Rogue One A Star Wars Story (2016).nfo
└───TV Shows/   
    └───Doctor Who (2005)/
        ├───tvshow.nfo
        ├───Specials/
        │   └───Doctor Who (2005) - s00e83 - The Day of the Doctor.720p.mkv
        │   └───Doctor Who (2005) - s00e83 - The Day of the Doctor.480p.mkv
        │   └───Doctor Who (2005) - s00e83.nfo
        └───Season 03/
            └───Doctor Who (2005) - s03e10 - Blink.mkv
            └───Doctor Who (2005) - s03e10.nfo
            └───Doctor Who (2005) - s03e10 - Blink.nfo
```
There are two nfo naming convention for episode and movie. Standard naming is recommended because Plex will choose the best version when refreshing metadata. If you use `File` naming, the nfo may changes if you are better version. The thumbnail of an episode should follow the same naming.

### Standard (Recommend)
#### Episode
```
<show name> - s<season>e<episode>.nfo
```

#### Movie
```
<moive name> (<year>).nfo
```

### File (Not recommend)
#### Episode && Movie
```
<File name>.nfo
```

## Show
`tvshow.nfo` show be in the show level folder.
### nfo
```xml
<tvshow>
    <title></title>
    <originaltitle></originaltitle>
    <sorttitle></sorttitle>
    <set></set>
    <mpaa></mpaa>
    <plot></plot>
    <tagline></tagline>
    <rating></rating>
    <premiered></premiered>
    <studio></studio>
    <genre></genre>
    <actor>
        <name></name>
        <role></role>
        <thumb></thumb>
    </actor>
</tvshow>
```

### Tags

|      Tag      | Required | Multiple | Working |                               Description                               |
|:-------------:|:--------:|:--------:|:-------:|-------------------------------------------------------------------------|
|     tvshow    |     Y    |     N    |   N/A   | Root tag                                                                |
|     title     |     Y    |     N    |    Y    | Title. Need for match.                                                  |
| originaltitle |     N    |     N    |    N    | Original Title. Plex does not accept it.                                |
|   sorttitle   |     N    |     N    |    Y    | Sort Title.                                                             |
|      set      |     N    |     Y    |    Y    | Collections.                                                            |
|      mpaa     |     N    |     N    |    Y    | Content Rating.                                                         |
|      plot     |     N    |     N    |    Y    | Summary.                                                                |
|    tagline    |     N    |     N    |    N    | Tagline. Plex does not accept it.                                       |
|     rating    |     N    |     N    |    Y    | Rating.                                                                 |
|   premiered   |     N    |     N    |    Y    | Originally Available. Format: yyyy-mm-dd                                |
|     studio    |     N    |     N    |    Y    | Studio.                                                                 |
|     genre     |     N    |     Y    |    Y    | Genres.                                                                 |
|     actor     |     N    |     Y    |    Y    | Cast.                                                                   |
|      name     |     N    |     N    |    Y    | Cast Name.                                                              |
|      role     |     N    |     N    |    Y    | Cast Role.                                                              |
|     thumb     |     N    |     N    |    Y    | Cast Thumbnail. It should be a URL with of a square image.<sup>1</sup>  |

<sup>1</sup>Square image works the best because the circle will be the center of image.

## Episode

### nfo
```xml
<episodedetails>
    <title></title>
    <aired></aired>
    <mpaa></mpaa>
    <plot></plot>
    <director></director>
    <writer></writer>
    <rating></rating>
</episodedetails>
```

### Tags

|       Tag      | Required | Multiple | Working |                               Description                               |
|:--------------:|:--------:|:--------:|:-------:|-------------------------------------------------------------------------|
| episodedetails |     Y    |     N    |   N/A   | Root tag                                                                |
|     title      |     N    |     N    |    Y    | Title. Need for match.                                                  |
|     aired      |     N    |     N    |    Y    | Originally Available. Format: yyyy-mm-dd                                |
|      mpaa      |     N    |     N    |    Y    | Content Rating.                                                         |
|      plot      |     N    |     N    |    Y    | Summary.                                                                |
|    director    |     N    |     Y    |    Y    | Directors.                                                              |
|     writer     |     N    |     Y    |    Y    | Writers.                                                                |
|     rating     |     N    |     N    |    Y    | Rating.                                                                 |

## Movie

### nfo
```xml
<movie>
    <title></title>
    <originaltitle></originaltitle>
    <sorttitle></sorttitle>
    <set></set>
    <rating></rating>
    <releasedate></releasedate>
    <plot></plot>
    <tagline></tagline>
    <mpaa></mpaa>
    <genre></genre>
    <writer></writer>
    <studio></studio>
    <director></director>
    <actor>
        <name></name>
        <role></role>
        <thumb></thumb>
    </actor>
</movie>
```

### Tags

|      Tag      | Required | Multiple | Working |                               Description                               |
|:-------------:|:--------:|:--------:|:-------:|-------------------------------------------------------------------------|
|     tvshow    |     Y    |     N    |   N/A   | Root tag                                                                |
|     title     |     Y    |     N    |    Y    | Title. Need for match.                                                  |
| originaltitle |     N    |     N    |    Y    | Original Title.                                                         |
|   sorttitle   |     N    |     N    |    Y    | Sort Title.                                                             |
|      set      |     N    |     Y    |    Y    | Collections.                                                            |
|      mpaa     |     N    |     N    |    Y    | Content Rating.                                                         |
|      plot     |     N    |     N    |    Y    | Summary.                                                                |
|    tagline    |     N    |     N    |    N    | Tagline. Plex does not accept it.                                       |
|     rating    |     N    |     N    |    Y    | Rating.                                                                 |
|   premiered   |     N    |     N    |    Y    | Originally Available. Format: yyyy-mm-dd                                |
|     studio    |     N    |     N    |    Y    | Studio.                                                                 |
|     genre     |     N    |     Y    |    Y    | Genres.                                                                 |
|     actor     |     N    |     Y    |    Y    | Cast.                                                                   |
|      name     |     N    |     N    |    Y    | Cast Name.                                                              |
|      role     |     N    |     N    |    Y    | Cast Role.                                                              |
|     thumb     |     N    |     N    |    Y    | Cast Thumbnail. It should be a URL with of a square image.              |