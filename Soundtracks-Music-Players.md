Music players are cool, but you don't need me to tell you that. They can bring a good vibe, set the mood or scene of a mod, or delve into the culture of the time. Anyway, this tutorial is meant to show you how to add a dynamic music player to your mod. We'll be using a template I made based on the player made for *Y of Korea*, but this applies to virtually all of the fancy music players you'll find in most mods. 

Link to the Sample Music Player: https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/Music%20Players/Sample%20Player.js

<sub>PS: If you'd like to use the 1930s music player, featured in 1932: Happy Days are Here Again, you can find it here. All I ask is you credit Thatchmaster: https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/Music%20Players/1930s-player.js</sub>

<img width="990" height="106" alt="image" src="https://github.com/user-attachments/assets/92a38c21-3c95-4b4e-8937-b6ab73827177" />

## Editing Songs

While this sample player features six copies of DARE by Gorillaz, you can find and edit them at the start of the function ```setupMusicPlayer()```. 

```js
    const song1 = new Song(
      "DARE", // Sets the song name
      "Gorillaz", // Sets the artist
      "https://upload.wikimedia.org/wikipedia/en/d/df/Gorillaz_Demon_Days.PNG", // Sets the image (such as the album cover)
      "https://audio.jukehost.co.uk/hCPMUdLNW5HfDjGgDD9dtuvEtSS7Sbc3" // Sets the raw music file.
    );
```

The lines are hopefully self-explanatory, but just in case, I've added little notes here for context. For hosting music files, you'll need to find a site that allows you to upload a raw .mp3 file, such as Jukehost. 

To add more songs, you'll need to make a new version of the above const, naming it something like "song7", etc etc. You'll also need to add it to the playlist at this part of the code

```js
    playlist.addSong(song1);
    playlist.addSong(song2);
    playlist.addSong(song3);
    playlist.addSong(song4);
    playlist.addSong(song5);
    playlist.addSong(song6);
```

## Alternate Playlists

Sometimes, the soundtrack might need to change mid-game. Such examples include the Dean path in *2004: Four More Wars!* or Rogers Morton in *Things That Never Were*. You can set most of that up here. Simply make new const declarations "altsong1", "altsong2", and so on and so forth. Then, you'll need to declare a new playlist next to where the first one was made...

```js
    playlist = new Playlist();
    deanSoundtrack = new Playlist();
```

...before setting up that playlist in a similar manner:

```js
    playlist.addSong(song1);
    playlist.addSong(song2);
    playlist.addSong(song3);

    deanSoundtrack.addSong(deansong1);
    deanSoundtrack.addSong(deansong2);
    deanSoundtrack.addSong(deansong3);
    deanSoundtrack.addSong(deansong4);
```
To activate this new playlist, simply call it like so: ```changePlaylist(deanSoundtrack);``` - obviously replacing deanSoundtrack with whatever you need to change it to.

## Ending Songs

Of course, plenty of mods like to play songs depending on what ending you got, and it's a well-known feature. To set it up, first define a variable like ```used = false;``` somewhere before the endingPicker function. Then, within the if statement for the ending, add this.

```js
    if (used != true) {
      const playlist = new Playlist();
        const song = new Song(
          "DARE",
          "Gorillaz",
          "https://upload.wikimedia.org/wikipedia/en/d/df/Gorillaz_Demon_Days.PNG",
          "https://audio.jukehost.co.uk/hCPMUdLNW5HfDjGgDD9dtuvEtSS7Sbc3"
        );
        playlist.addSong(song);
      changePlaylist(playlist);
      
      used = true;
    }
```

Wrapping it under the "if used != true" ensures that the song does not restart upon reentering the ending screen from the map. 

## Editing the Music Player

The main reason I added a sample player was to serve as a template for any edits that are needed. Here are some directions for editing the music player. Most of the code has comments, so everything should be readable and accessible.

* For example, I've commented at the end of all of the lines relating to images, such as the play, pause, and volume buttons. As long as they're the same size as these template images, you should be able to replace them as needed. You can find these links by searching for ```playPauseButton.src```, ```nextButton.src```, etc., etc. in the file.
* Editing the text color can be done by finding ```infoContainer.style.color```. 
* To change the color of the white part of the music player, find ```#player``` in ```music.textContent``` and replace ```background-image: url("https://upload.wikimedia.org/wikipedia/commons/d/d2/Solid_white.png");``` with ```background-color: #000000;```. You can also just replace the background image URL as needed.

That should be everything you need to add a cool music player to your mod. If there's a music player in a mod you'd like to use, don't be afraid of asking the developer if you can use it, or at least crediting them. I'm down to add more music players to this repository later on with permission.