Hello!

This is the README file. This will act as a guide to help you get started.

This music player doesn't come with any songs!! You need to load the songs. However it does mean that this is 100% Offline.

Every song has to be in mp3. Well... Not really mp3. There are very specific especially since this was made with the SDL libararies.

Keep in mind that this project was a side one and not normally something i'd make. I just got tired of the ads on spotify, like really listen to ads that lasts ~25s 5 times in a row. Its too much.

I used SDL because I am way to lazy to convert and translate everything from windows.h to support linux or mac. Since I often live on multiple OS. It's not sufficient. So I used a library. I often don't like using libraries as you can tell.

How to get started.

Before you actually get started, its important to note that to not mess anything up that you use the user specific folder which is songLib. All normal uses cases happen via that folder.

However if you do want to tinker around feel free to check out or change the other folders. Just be warned that if you do mess something up then run the program the program may fail. There isn't really a sep file that will tell you what went wrong so, take it as a warning.

First download a piece of music that you'd like to be able to play.

Then place it inside of songLib.

Optionally, if you want to be able to have a album cover or image representing the song, you can drop a 1:1 image into "AlbumCoverFolder", just title it the exact name of your song file down to '.mp3', also I never tested the program with MP3 when mp3 is uppercase so a MP3 may not show up
Anyways back to the album cover/song image. after naming it the exact name of the song with the .mp3 add on .png its also worth telling that it has to be a png. (Technically the way sdl_image works it doesn't have to be a png it could be a jpeg however it needs to end in .png)
An example of how the image name would look like is examplesongname.mp3.png
You can also make a description. 
All description files end in .desc. All the desc files are stored under SongDescFolder. Keep in mind that SongDescFolder, and AlbumCoverFolder are all in the songLib folder.
When making a desc file, feel free to add anything. Commonly I placed my desc files in the format of 
Artist: examplesongartist
Released: examplesongdate
Song Name: examplesongname
How it can be anything. You also can write raw ascii. its basically a normal txt file just using desc as a file organizer.
naming is very similar to how the images are named. You take the entire name of the song down to the .mp3. Then you add .desc at the end. It should look something like: examplesongname.mp3.desc
To even run this you need to have songLib have atleast one song in it.

Playlists are coming soon.