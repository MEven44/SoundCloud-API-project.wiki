#  on-the-stage, 

a clone to the famous soundcloud [soundcloud](soundcloud.com)

This project done over a period of 3 weeks under the supervision of a senior programer,

under specific guidelines, time restrictions, and regular standup meetings.

the backend of the project done by express and the frontend by react-js and redux

to show the understanding of handling bigger amount of data.


this app will show the ability to store sound files in the database and relate them to users and albums.

# API Documentation

this link will take you to the API routes documentation[link](https://github.com/MEven44/SoundCloud-API-project/blob/main/frontend/API-docs-SoundCloud.md)


# Data Base schema

![on-the-stage data base schema](https://github.com/MEven44/SoundCloud-API-project/blob/main/frontend/soundcloud_dbdiagram.png)


# feature list 
the below features will be applied to songs and albums

Create:

Showcase error handling for failed cases.
Successfully create item (whatever it is your website does).
Read:

Previously created item should now be visible somewhere. Showcase this.
Update:

Successfully update item.

Showcase item being changed.

Delete:

Delete item successfully.



# Redux store shape
store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
      optionalOrderedList: [],
    },
    singleSong: {
      songData,
      Artist/User: {
        artistData,
      },
      // Not a required feature for first 2 CRUD features
      Album: {
all Albums: {
         Album by User Id: {     },
         Album by id: {      },
    },
  },
  
  // slice of state to keep track of the song being played
  // and to keep track of playlist/album for continuous play.
  songPlayer: {
    currentSong: { songData }
   
     
    }
  },
};




