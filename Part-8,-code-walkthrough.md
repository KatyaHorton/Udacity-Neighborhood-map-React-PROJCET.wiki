## General notes: 

- if you have issues with API keys, wright it to the reviewer in the notes and ask him to put in his API key.

**1.** 

- Google and Foursquare APIs are created. For details: [Walkthrough project setup](https://github.com/KatyaHorton/Udacity-Neighborhood-map-React-PROJCET/wiki/Part-1,-Walkthrough-project-set-up).

- map is running in browser.  

- request for Google Maps API is made in 

**2.** 
- create **FoursquareDataAPI.js** component. 
- get data from the Foursquare. 
- use error handlers in case data was not received.

```Javascript

//error handler
function handleErrors(response) {
    if (!response.ok) {
        throw Error(response.statusText);
    }
    return response;
}

//gets a responce froFoursquare containing restaurants around Greenwich
export const getAllPlaces = () =>
  fetch(`https://api.foursquare.com/v2/venues/search?ll=51.48257659999999,-0.0076589&radius=10000&intent=browse&query=restaurant&client_id=2EIUKRSH1HE350VDDFQC122U51WVYKGN3VHHAMKQ4X4LI0KB&client_secret=TVM0XXYWKQYSB5UUV1GEUHGHETIDUU1DYPG4ITSQHOST5PGU&v=20180820`)
    .then(handleErrors)
    .then(res => res.json())
//gets array of venues 
    .then(data => data.response.venues)

```

**3.**

- in **App.js** import **FoursquareDataAPI.js**
- create state to handle data
- update ```locations``` after component mounts

```Javascript
...
import * as FoursquareDataAPI from './components/FoursquareDataAPI.js'

class App extends Component {

	state = {
		locations: []
	}

  componentDidMount() {
//after component mounts check for errors
		function handleErrors(response) {
			if (response.ok) {
				throw Error(response.statusText);
			}
			return response;	
		}
//update state of locations with the data fetched from Foursquare API		
		 FoursquareDataAPI.getAllPlaces()
			 .then((locations) => {
			 this.setState({locations})
		 }).catch((error) => {
			 alert('Sorry! Error occurred whilst loading data 
                         from FourSquare API. Locations data will not be displayed ')
		 })
	}
...
```


**4**

Update (create) **MapContainer.js** file: 

```Javascript
import React, { Component } from 'react';
//imports ‘withGoogleMap’ (a Higher Order Component)
//‘GoogleMap’ (which is going to take in map props)
import { withGoogleMap, GoogleMap, Marker } from 'react-google-maps';

class MapContainer extends Component  {


   render() {  
//creating a constant that uses both 'withGoogleMap' and 'GoogleMap'
   const Map = withGoogleMap(props => (
	   
	   <GoogleMap
        defaultCenter = { this.props.defaultCenter }
        defaultZoom = { this.props.defaultZoom }
	    locations= {this.props.locations}
      >   
	   
	   </GoogleMap>
	  
   ));
// return the const we just created in a div that takes in props of ‘containerElement’ and ‘mapElement’   
   return(	
      <div>
        <Map
          containerElement={ <div style={{ height: `500px`, width: `500px` }} /> }
          mapElement={ <div style={{ height: `100%` }} /> }
        />
      </div>
   );
   }
}; 

export default MapContainer;
```

 