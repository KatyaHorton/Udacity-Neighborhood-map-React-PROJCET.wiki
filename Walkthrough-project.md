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

```https://maps.googleapis.com/maps/api/geocode/json?address=Greenwich,London&language=en&KEY=AIzaSyBsv_FaIbW-FpKo2UwUza6KWJZPNTqeGGA```

**Results**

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
