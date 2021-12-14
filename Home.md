Welcome to the VideoPlayer wiki!


# Use Case

The class can be used to present a set of videos that can be on the machine itself or on a google link

`$player=new Player();`

`$player->setVideos('http://www.w3schools.com/html/movie.mp4,http://www.w3schools.com/html/mov_bbb.mp4,http://www.w3schools.com/html/movie.mp4');`

`$player->setLoop(0);`

`$player->doHTML();`

# Video size

By default the video is 320x240.

These dimensions can be changed using the public `setDimention($width, $height)` method.

You can also change the width using public `setWidth($width)` or the height using public `setHeight($height)`.

# List of Videos

The videos to be played can be added using the public `addVideo($newVideo)` method or alternatively using the public `setVideos($listOfVideos)` method providing a comma-separated list of videos.

example:

`$player->setVideos('http://www.w3schools.com/html/movie.mp4,http://www.w3schools.com/html/mov_bbb.mp4,http://www.w3schools.com/html/movie.mp4');`


# Automatic start of the video

The video can start automatically using the public `setAutoplay($autoplay)` method, providing 1 or "autoplay" as parameter.


# Looped

With the method public `setLoop($loop)` passing the value 1 the list will continue in loop, and with the value 0 the list will only be played once.