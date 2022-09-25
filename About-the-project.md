#  on-the-stage, 

a clone to the famous soundcloud [soundcloud](soundcloud.com)

This project done over a period of 3 weeks under the supervision of a senior programer,

under specific guidelines, time restrictions, and regular standup meetings.

the backend of the project done by express and the frontend by react-js and redux

to show the understanding of handling bigger amount of data.


this app will show the ability to store sound files in the database and relate them to users and albums.

# API Documentation

this link will take you to the API routes documentation [follow this link](https://github.com/MEven44/SoundCloud-API-project/blob/main/frontend/API-docs-SoundCloud.md)


# Data Base schema

![on-the-stage data base schema](https://github.com/MEven44/SoundCloud-API-project/blob/main/frontend/soundcloud_dbdiagram.png)


# feature list 
the below features will be applied to songs and albums

Create: create a new song or album.

Showcase error handling for failed cases.

Read: show all songs and a single song

Update: update a song or an album details

Showcase item being changed.

Delete:

Delete item successfully.



# Redux store shape
store = {
  session: {},
  songs: { data from back end will shape into it }
    for example : songs: { songsList :[... ], currentSong: }
 
      // Additional CRD
  Album: { data from back end will shape here }

  
  
 
   
     
    }
  },
};




