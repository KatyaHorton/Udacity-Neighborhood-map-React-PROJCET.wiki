## 1. Basic components structure (example):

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


## 2. basics react concept behind App life cycle in react
• Discuss simple app

• Pass props from parent to child

• And on click event pass parameters from child to parent

• There should be single point of Action inside App.js – the top parent

• Refer to project 7

## DETAILED AND GOOD EXPLANATION FOR ONCLICK EVENTS IN REACT:

### **[props-to-parent-component-in-react-js](https://stackoverflow.com/questions/22639534/pass)**

**Time 1:53:30 - [YouTube video by Eman Zaghlul](https://www.youtube.com/watch?v=Uw5Ij56RhME&t=5s)** - comments on the process: 

- we have a child

- we have a parent 

- the parent defines a ```handleChildClickEvent``` => do what ever needed when child is clicked

- ```handleChildClickEvent``` is expected to have an event argument

- reading the event values => manipulate the state of the application => do it in the ```handleChildClickEvent```

- parent in the render function returns the child element, and at the onClick props it passes to the child ```handleChildClickEvent```


# TO OUR CASE: 

- parent: ```App.js``` file
- child: ```Map.js``` file (and more 'kids' of Map or List components)
- ```onMarkerClick``` happens inside a child (Map), and we need to change the application state based on ```onMarkerClick``` event 
- we pass parameters to the even in child and it will be seen in the handleChildClick method =>
- it will set the state of the app to what ever value 
- it will make the app render - refresh the UI and change what ever state: 
1) centre of the map
2) zoom value
3) selected item index
4) ETC

**PASSING EVENTS FROM CHILD TO PARENT IN ORDER TO EXECUTE SMTH**

# POINT OF REACT - SINGLE POINT OF ACTION! 

=

# APP.JS is responsible for managing the whole application state!

Meaning all markers - they all go to the same method in the App.js -  ```handleChildClickEvent``` 



------

# Tips: 

1. Relate actions **ListView Item key press event** and **Marker click event** - both of them do the same action! 
 
2. Event **happens in the Child component**, but wants to do **action in the whole application** (change the state in the whole application).

3. Click evena has to be related 

------

## Diagram example PARENT-CHILDREN RELATIONS

### Notes:

- if both of the children manipulate the same value the result will be the same

- state of the application **might be**:

```Javascript
state = {
 center 
 zoom 
 value
// selectedMarkerIndex = index of the item in the locations list 
// that is the key between theMarkerClickEvent and itemClickEvent (onItemKetPress)
 selectedMarkerIndex
}
```

- marker and list items - have the same corresponding index value 


- if marker ('''markerClickEvent''') or item ('''itemClickEvent``) are press: 

a) they should update 

b) trigger 
```Javascript
// that will re-render the whole app
setState({
  selectedMarkerIndex = newValue
})
```

- inside ```App.js``` define a centralised ```handleMarkerClickEvent``` method, responsible for: 
a) updating the state (```setState```) to what ever value the selected:

```Javascript
setState({
  selectedMarkerIndex = newValue
})
```

---------

```Javascript
<App>

  state = {
    locationsArray = [],
    selectedMarkerIndex: -1,
// set map centre to the default lat-lng for your application
    center: {}, 
    zoom: {}
  }

//define a function to change the states of the application 

  handleMarkerClickEvent = (event, latlng, index) => {
    this.setState({
      selectedMarkerIndex = index,
      center = latlng // the clicked or selected marker latlng 
    })
  }

  handleMarkerCloseEvent = (event) => {
// reset the state value to default
   this.setState({
    locationsArray = [],
    selectedMarkerIndex: -1,
    center: // defaultMapCenter, 
    zoom: //defaultMapZoom
})
  }

//when the infowindow is closed reset the map centre  to the default init value and same the zoom

//we want  both of the components to refer to the same function inside of an App.js
  <ListItems     
    
// onMarkerClick replaced by onKeyPressed
    onKeyPressed = this.handleMarkerClickEvent
    locationsArray = { // locations or venue array that we get from foursquare } 
   />

  <Map 
    onMarkerClick = this.handleMarkerClickEvent
    locationsArray = { // locations or venue array that we get from foursquare } 
  />
<App/>
```


------------

Composite Map using React


```Javascript
  <Map>
//the marker click will be done from inside the CompositeMapUsingReact
    <CompositeMAPUsingReact 
      onMarkerClick = this.props.onMarkerClick
    />
  </Map>
```



# RECAP: 

- we passed event handles from App.ja => Map.js => CompositMAPComponent.js

- when the marker click event fiers inside the CompositMAPComponent.js  =>

- it will execute the handleMarkerClickEvent inside App.js =>

- resets the application states => 

- renders UI