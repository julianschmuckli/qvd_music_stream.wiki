In order to provide your own tracks and data, you have to build your own backend. It doesn't matter what framework or programming language do you want to use. Just build your own REST API.

> **Important:** Since the project is based on JavaScript, you should check that you allow cross-origin requests. You can achieve this, when you send in the response header the attribute `Access-Control-Allow-Origin`. For example in PHP, add the following at the top of your script: `header("Access-Control-Allow-Origin: *");`

### Config
To change the backend endpoints, just open the `Endpoints.js` file in the `src` folder. There you will find these attributes:

```js
export const Endpoints = {
  new_tracks: "https://qvd-music.com/backend/stream/tracks/new.php", //Listing new tracks on the front page
  search_tracks: "https://qvd-music.com/backend/stream/tracks/search.php?q=" //Search on the top of the front page
}
```

### Get new releases
This section is always on the top of the page. It represents the latest and newest tracks.

![New releases section](https://i.imgur.com/OAm33gW.png)

The releases are all stored in an array, which will be displayed also in this order.

```json
{
    "status": true,
    "tracks": [
        {
            "id": "1",
            "track_name": "Take Your Pain Away",
            "artist": "Quinten van der Dam",
            "release_date": "2019-02-09", 
            "new": "1",
            "cover_path": "https://i1.sndcdn.com/artworks-000485899176-e28rdl-t500x500.jpg",
            "track_path": "/stream/downloads/quintenvanderdam/take_your_pain_away.wav"
        }
    ]
}
```

### Search for tracks
To be able to search through all your tracks, the front page offers also a searchbar. Get the search param via a GET parameter. 

![Searchbar](https://i.imgur.com/RgjXerp.png)

The response itself looks exactly the same like the new tracks listing:

```json
{
    "status": true,
    "tracks": [
        {
            "id": "1",
            "track_name": "Take Your Pain Away",
            "artist": "Quinten van der Dam",
            "release_date": "2019-02-09", 
            "new": "1",
            "cover_path": "https://i1.sndcdn.com/artworks-000485899176-e28rdl-t500x500.jpg",
            "track_path": "/stream/downloads/quintenvanderdam/take_your_pain_away.wav"
        }
    ]
}
```