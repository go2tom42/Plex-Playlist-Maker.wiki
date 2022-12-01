What the script does

1] Asks if you only want live action  

2] Asks what type of play list (All in one, 50, or 100)  

3] Contacts your Plex server for a list of libraries  

4] Contacts your server for Episode and Movie info using info from #3. (one connection per library)  

5] Loads the playlist.csv file  

6] Either drops items based on #1 or moves on the #7  

7] Using the csv file it searches the results from #4 to get PlexIDs for titles on csv  

8] Saves the csv with PlexIDs included as PlexIDs.csv  

9] Combs through PlexIDs.csv, dividing titles by groups defined using the "Category" header  

10] Asks if you want to include a Category and shows a list of Shows & Films for each Category (if only 1 Category, no question)

11] Takes results from #10 and creates a playlist with the PlexIDs on your Plex Server  

12] Updates Thumb image for the playlist on your Plex server  