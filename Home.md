Welcome to the VideoPlayer wiki!


# Use Case

The class can be used to present a set of videos that can be on the machine itself or on a google link

`$player=new Player();`

`v=t1GKQnBbjCU,http://www.w3schools.com/html/mov_bbb.mp4,https://www.youtube.com/watch?v=SCTXPhxvU9s&t=476s');`

`$player->setVideos('http://www.w3schools.com/html/movie.mp4,http://www.w3schools.com/html/mov_bbb.mp4,http://www.w3schools.com/html/movie.mp4');`

`$player->setLoop(0);`

`$player->doHTML();`
