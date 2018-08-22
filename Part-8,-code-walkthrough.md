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
import { withScriptjs, withGoogleMap, GoogleMap } from 'react-google-maps';
import MarkersContainer from './MarkersContainer'


const MapContainer = withScriptjs(withGoogleMap((props) =>{

let defaultCenter = props.defaultCenter;
let defaultZoom = props.defaultZoom;
	
const markers = props.locations.map( location => 
									<MarkersContainer
									location = {{ lat: location.location.lat, lng: location.location.lng }}
									key={location.id}
									name = {location.name}
												  />
)	

	return (
		<GoogleMap
			defaultZoom={ defaultZoom }
       		defaultCenter = { defaultCenter }
		>
		{ markers }
		</GoogleMap>
		
	)
	
})
)

export default MapContainer;
```


**5.**

Create **MarkersContainer.js**:

```Javascript
import React, { Component } from 'react';
import { Marker } from "react-google-maps"
class MarkersContainer extends Component  {
    render() {
        return (
            <Marker
				position = {this.props.location}
				name = {this.props.name }
            >			
            </Marker>
        )
    }
}
export default MarkersContainer
```

 
**6.**

Updates in **App.js**:

```Javascript
import React, { Component } from 'react';
import logo from './logo.png';
import './App.css';
import MapContainer from './components/MapContainer.js'
import * as FoursquareDataAPI from './components/FoursquareDataAPI.js'


class App extends Component {
	
	state = {
		locations: [],
		defaultCenter: { lat: 51.5, lng: 0 }, 
        defaultZoom: 13 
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
			 alert('Sorry! Error occurred whilst loading data from FourSquare API. Locations data will not be displayed ')
		 })
	}
	
  render() {
	  console.log('Locations:', this.state.locations );
    return (
      <div id="main">
		
		<header id="header">
          <img src={logo} id="header-logo" alt="header-logo" />
          <h1 className="App-title">Restaurants in Greenwich</h1>
        </header>
{/* passing props and states to MapContainer */}
		<MapContainer
				locations = { this.state.locations }
				defaultCenter = { this.state.defaultCenter }
				defaultZoom = { this.state.defaultZoom }
		 		googleMapURL={`https://maps.googleapis.com/maps/api/js?key=AIzaSyC-qQFJpin2n9dhMsENQ0n6P34eZkix0h8&v=3.exp&libraries=geometry,drawing,places`}
				loadingElement={<div style={{ height: `100%` }} />}
				containerElement={<div style={{ height: `600px`, width: `600px` }} />}
				mapElement={<div style={{ height: `100%` }} />}
		
		/>
		
		
      </div>
    );
  }
}
export default App;

```