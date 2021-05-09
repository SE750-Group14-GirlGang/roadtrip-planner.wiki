## Mapbox
### Aspects of Mapbox used

There are many different tools and services that Mapbox provides, but for our project, we decided to use the following:
- Mapbox GL JS
- Geocoder
- Marker

## Spotify
### Authorization
There were four optional flows to obtain authorization to Spotify. We decided on the **authorization code flow**.
- The user grants permission to the web app once for the scopes 
- We prompt the user to a webpage where they can choose to grant access to their data.
- An access token and a refresh token is received.
- The access token is valid for an hour. A new one needs to be requested using the refresh token after this time.

![](https://developer.spotify.com/assets/AuthG_AuthoriztionCode.png)

### API Calls
Many of the Spotify API calls were made with the help of [spotify-web-api-js](https://github.com/JMPerez/spotify-web-api-js).

Installation:
`npm install -S spotify-web-api-js`

Example:
```
const spotify = new SpotifyWebApi();
spotify.setAccessToken(accessToken);

spotify.requestMethod().then((response) => handleResponse);
```

We give the access token and the built-in methods take care of the rest.