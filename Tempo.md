### Summary
Tempo is an Android application that will provide users with songs customized to fit their workout.  Tempo takes the best of exercise and music applications, combining them in a simple and easy-to-use fashion while additionally crafting the song selection to enrich the user’s run.

### Urgent Items
 * [ ] Order (new) Android dev with step counter by Feb 11.

### Project Members
* Hayden Carothers
* Greg Pregulman
* Drew Wallace
* Eric Wenski

### UI Mockups
![History](http://i.imgur.com/G9RCJcj.png?1) ![Hub](http://i.imgur.com/FpDllmm.png?1)  ![Now Playing](http://i.imgur.com/H7d8LCo.png?1) ![Playlists](http://i.imgur.com/PiiIIep.png?1) 

![Settings](http://i.imgur.com/UTTlQnf.png?1) ![Initial Selection](http://i.imgur.com/3YbXs4W.png?1) ![Songs](http://i.imgur.com/BycEcuG.png?1) ![Workout Stats](http://i.imgur.com/XSYvI63.png?1)

### Midterm Goals
* Connect to Google Play library and create clusters using K means clustering. Be able to see the clusters.
* K means clustering features:
    - Features from Echo Nest API - various song data.
    - User Generated Features - Steps per minute - show working in app.
* Stream song from the Google Play library to the application.

NOTE: These are subject to change pending whether or not we can make these ideas work.

### Meeting Times
During Lab on Monday: 1:00pm - 2:50pm
Wednesdays @~7:00pm

# Final Blog Post
### What is Tempo?
Tempo is an Android application that takes the user's steps per minute and uses that to choose a song that has a beats per minute similar to that.

[![Tempo Demo](http://img.youtube.com/vi/SbvKQ8h5CY4/0.jpg)](http://www.youtube.com/watch?v=SbvKQ8h5CY4)

### So, how Tempo works...
From the main menu, the user can choose to start their run. The application presents the user with five songs. If the user doesn't like any of the songs, they can choose to reset the selection. The song that the user picks starts playing and the application begins reading the user's steps per minute every fifteen seconds. The most recent steps per minute is sent to our server to get a similar song. The server connects to the user's Google Play Music account to get songs and playlists. Every time a workout starts, a new playlist is created named Tempo with a date/time stamp. If a song reaches its completion, it is added to the playlist. If the song is skipped or the user hits stop, it is not. The stop button effectively ends the playlist and the workout.

### Other features of Tempo
Tempo has a step counter feature that lets a user view the number of steps they have taken since they opened the menu. They can also view their steps per day for the previous seven days. Furthermore, Tempo allows users to view their playlists from Google Play Music and play them from any point in the playlist. In addition, Tempo allows users to set their steps per minute or ignore the steps per minute for choosing the next song.

### How we choose songs
The Tempo application connects to our server in order to make requests for songs and playlists. The server itself makes requests to the Unofficial Google Music API to get the user's songs, playlists, and stream URLs for the songs. Then all the songs are run through the Echo Nest API to get information, in order to make our selections more accurate. The server uses that information in order to create clusters of similar songs. The songs presented to the user at the start of their workout are from five of the clusters and each subsequent song will be from the same cluster.

### How it looks
![Choose first song](https://lh5.googleusercontent.com/JUfFtmvTl5sIgD88kEIgxYMZ5ZtaUyw02uWQDy2aN-uzf5YkRd19f2GA8Ilfqf4iUQeQUi4Ve-PXWdI=w1896-h956) 
![Now playing](https://lh3.googleusercontent.com/_pRqLV-flQ4PbId_XWVLP_wr1ufi4HUHstpyHtWmSwCeptG068rJfhWH8xVtUJ6H0xJxnfXEKE7fbnY=w1896-h956)
![Home](https://lh5.googleusercontent.com/NglBejFXqkjbDS0m0lNC7WZRIn1YLgpxHiixc4wClUVL_wk6l8BdhKDQumzNU8HZYTIrgFipbJ9aEpE=w1896-h956)
![Playlists](https://lh5.googleusercontent.com/pqEocB6g06LlXPU2ukxzjkDl6tILkMsznTwLViDlMfDCjS4npHt7mx-G9qvncemRzgNgBIwrjBZSGEE=w1896-h956)