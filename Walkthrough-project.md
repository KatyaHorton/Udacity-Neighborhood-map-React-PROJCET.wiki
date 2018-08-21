## 1. Generating the required API Keys on Google Maps

- create/sign in into your gmail account

- create a new project on [API Google](https://developers.google.com/maps/documentation/javascript/get-api-key)

- enable APIs and Servises (**JavaScript APIs**)

- leave your card details

- in **Google Maps => APIs => Credentials** get API keys

----------

## 2. Foresquare API keys

- create accoun in [Foursquare developers](https://foursquare.com/developers/apps)

- getting started [guide](https://developer.foursquare.com/docs/api/getting-started)   

- [Authentication](https://developer.foursquare.com/docs/api/configuration/authentication)

- ```**https://api.foursquare.com/v2/venues/search?ll=40.7,-74&client_id=CLIENT_ID&client_secret=CLIENT_SECRET&v=YYYYMMDD**```

```ll```  lat long

```CLIENT_ID``` the client ID we get

```CLIENT_SECRET``` the secret key we get

```v=YYYYMMDD``` vision year

- venues is locations, *but it is not time for them yet* 👍 


## 3. Choose a place, get its latlng using googlemapsapi geocode api

- request

```https://maps.googleapis.com/maps/api/geocode/json?address=Greenwich,London&language=en&KEY=AIzaSyBsv_FaIbW-FpKo2UwUza6KWJZPNTqeGGA```

- results

```
{
   "results" : [
      {
         "address_components" : [
            {
               "long_name" : "Greenwich",
               "short_name" : "Greenwich",
               "types" : [ "neighborhood", "political" ]
            },
            {
               "long_name" : "London",
               "short_name" : "London",
               "types" : [ "postal_town" ]
            },
            {
               "long_name" : "Greater London",
               "short_name" : "Greater London",
               "types" : [ "administrative_area_level_2", "political" ]
            },
            {
               "long_name" : "England",
               "short_name" : "England",
               "types" : [ "administrative_area_level_1", "political" ]
            },
            {
               "long_name" : "United Kingdom",
               "short_name" : "GB",
               "types" : [ "country", "political" ]
            },
            {
               "long_name" : "SE10 9NN",
               "short_name" : "SE10 9NN",
               "types" : [ "postal_code" ]
            }
         ],
         "formatted_address" : "Greenwich, London SE10 9NN, UK",
         "geometry" : {
            "location" : {
               "lat" : 51.48257659999999,
               "lng" : -0.0076589
            },
            "location_type" : "APPROXIMATE",
            "viewport" : {
               "northeast" : {
                  "lat" : 51.4895247,
                  "lng" : 0.0083485
               },
               "southwest" : {
                  "lat" : 51.4756274,
                  "lng" : -0.0236663
               }
            }
         },
         "place_id" : "ChIJ83WZp86p2EcRbMrkYqGncBQ",
         "types" : [ "neighborhood", "political" ]
      }
   ],
   "status" : "OK"
}
```

- take location lat long
```
    "geometry" : {
            "location" : {
               "lat" : 51.48257659999999,
               "lng" : -0.0076589
            }
```

## 4. How to use Foursquare to get list of data about locations

- **request**

- construct the locations array.
- https://developer.foursquare.com/docs/api/venues/search
- ```https://api.foursquare.com/v2/venues/search?ll=51.48257659999999,-0.0076589&radius=10000&intent=browse&query=pub&client_id=2EIUKRSH1HE350VDDFQC122U51WVYKGN3VHHAMKQ4X4LI0KB&client_secret=TVM0XXYWKQYSB5UUV1GEUHGHETIDUU1DYPG4ITSQHOST5PGU&v=20180708```

- **response**

```
{
"meta": {
"code": 200,
"requestId": "5b7bf258f594df740f7af6b3"
},
"response": {
"venues": [
  {
"id": "4b70bbc1f964a520152c2de3",
"name": "Swan & Mitre (Original Pub Company)",
"location": {
"address": "260-262 High St",
"lat": 51.40719722256824,
"lng": 0.011589783206757515,
"labeledLatLngs": [
  {
"label": "display",
"lat": 51.40719722256824,
"lng": 0.011589783206757515
}
],
"distance": 1135,
"postalCode": "BR1 1PG",
"cc": "GB",
"city": "Bromley",
"state": "Greater London",
"country": "United Kingdom",
"formattedAddress": [
  "260-262 High St",
  "Bromley",
  "Greater London",
  "BR1 1PG",
  "United Kingdom"
],
},
"categories": [
  {
"id": "4bf58dd8d48988d11b941735",
"name": "Pub",
"pluralName": "Pubs",
"shortName": "Pub",
"icon": {
"prefix": "https://ss3.4sqi.net/img/categories_v2/nightlife/pub_",
"suffix": ".png"
},
"primary": true
}
],
"referralId": "v-1534849624",
"hasPerk": false
}

ETC
```

(we have an array of locations)

- clear view: 

```
https://api.foursquare.com/v2/venues/search?
ll=51.4,0
&radius=10000
&intent=browse
// not PLURAL! 
&query=pub 
&client_id=2EIUKRSH1HE350VDDFQC122U51WVYKGN3VHHAMKQ4X4LI0KB
&client_secret=TVM0XXYWKQYSB5UUV1GEUHGHETIDUU1DYPG4ITSQHOST5PGU
// the date you created your project
&v=20180820
```

- we are using this URL to get locations array for markers:
1)  to be displayed in our map and 
2) shown on our list view

- description of the [Parameters of Foursquare search](https://developer.foursquare.com/docs/api/venues/search)


## At this stage we got: 

- google Maps API Key
- Foursquare API keys and IDs
- we got LL values for an address whatever city we choose 
- we used this lat lng value to construct our search URL to get the locations array which is our first target


## 5. ARC extension. Visually see: The Data response.

**Active Restful Client**

[TEST RESPONSE FROM SERVER WITHOUT](
https://chrome.google.com/webstore/detail/advanced- rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)

Opens in a separate window.


## 6. Choose which map component you are going to use 

• Simple google maps Api as we studied in the lessons
• or google-maps-react
• or react-google maps

## ! Create new folder (you will be creating an application there)

[react-google maps] (https://medium.com/@yelstin.fernandes/render-a-map- component-using-react-google-maps-5f7fb3e418bb)


## What is done:

- we build a simple app that renders react-google-maps component

## 7. Basic components structure:
• CompositeGoogleMap.js,

• Footer,

• Header,

• ImageViewer,

• InfoWindowContent,

• Location.js,

• Map.js,

• SearchPlaces,

• App.js

• MapsDataAPI

 

