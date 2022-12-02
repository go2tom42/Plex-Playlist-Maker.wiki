![](https://github.com/go2tom42/Plex-Playlist-Maker/raw/master/docs/wiki-csv.png)
| Header      | Required | Description     |
| :---        |    :----:   |          :---|
| Order	      | True        | Number, must have leading 000's |
| Source	  | False       | Include because it helps creator when building the csv |
| Type	      | True        | movie / episode, as determined by Plex|
| Category    | True        | These are the categories the end user will be asked if they want to include |
| LiveAction  | True        | True / False |
| YearMade	  | True        | Year the movie or episode was release |
| PlexTitle	  | True        | Title given by Plex |
| Episode	  | False       | Include because it helps creator when building the csv |
| EpisodeName |	True        | If Show, title of episode given by Plex |
| StoryTime	  | False       | Include because it helps creator when building the csv |
| PlexId      | True        | Must be "NULL" |

