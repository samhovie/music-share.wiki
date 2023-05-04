Welcome to the music-share wiki!

**Features:**

_Song CRUD (full)_
1. Upload a track
2. Delete a track
3. Update a track
4. View tracks
6. Logged in users can post songs
7. Logged in users can edit and delete their own songs
8. All users can view certain playlists and tracks
9. Users can listen to songs on continuous playback

_Playlist CRUD (full):_
1. Create playlist
2. Add and delete songs on the playlist
3. Delete entire playlist
4. Users can view most recently created playlists

__Likes CRUD (full):_
1. Logged in users can like playlists and songs
2. Logged in users can unlike playlists and songs

_User CRUD (full)_
1. User Login
2. User Signup
3. Delete User
4. View Account
5. Update Account
6. Logged in redirects to profile page
7. Logged out redirects to home
8. Demo User to try out the website
9. User can't use some features without logging in

![SoundCloudDatabaseSchema](https://user-images.githubusercontent.com/111308700/236076298-3571e661-1276-4a56-8124-d762301da463.png)

Users
-Sign up
When not logged in, able to sign up by entering email, username, password.
I would like the website to log me in upon successful completion of the sign-up form
Upon entering invalid data, errors must be visible and valid form data should stay while invalid form data should be cleared

-Log in
When not logged in, am able to enter username or email and password
I would like the website to log me in upon successful completion of the sign-up form
Upon entering invalid data, credentials should be cleared and not inform what credential is invalid.

-Demo 
Can visit the site as a demo user from both the sign up and login pages.

-Log out
Can log out from any page on the site


Songs

As a logged in user, I am able to create (upload) audio files.
After creation, should send me to the song’s details page
Logged in or not, I want to be able to view the most recently posted songs
Logged in or not, I want to be able to view a specific song, its comments, its likes, and details.
Logged in or not, I should be able to play and navigate through the song, and to the next song
Logged in as the artist of a song, I want to be able to edit a song’s details 
Logged in as the artist of a song, I should be able to delete the song off of the app
After delete, should send me to my songs page

Playlists

Only while logged in as a user, I am able to create a new playlist.
After creation, should send me to the playlist’s details page
Logged in or not, I want to be able to view the most recently posted playlists
Logged in or not, I want to be able to view a specific playlist, its likes, details, and its songs.
Logged in or not, I should be able to play songs in the playlist
Only while logged in as the creator of the playlist, I want to be able to edit the playlist’s details
Only while logged in as the creator of a playlist, I should be able to delete the playlist off of the app
After delete, should send me to my playlists page

Albums

Only as a logged in user, I am able to create a new album.
After creation, should send me to the album’s details page	
Logged in or not, I want to be able to view the most recently posted albums
Logged in or not, I want to be able to view a specific album, its likes, details, and its songs.
Logged in or not, I should be able to play songs in the album

Only while logged in as the creator of the album, I want to be able to edit the album’s details	
Only while logged in as the artist of an album, I should be able to delete the album off of the app
After delete, should send me to my albums page

Comments
Only as a logged in user, I should be able to leave comments on songs, playlists, and albums
Logged in or not, I should be able to view a song’s comments
I should be able to edit comments I have written.
I should be able to delete comments I have written.





