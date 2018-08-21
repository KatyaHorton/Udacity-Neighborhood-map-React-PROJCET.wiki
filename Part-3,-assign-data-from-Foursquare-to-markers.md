## Assign data from Foursquare to markers: 

1.  ```App.js``` will: 

- use ```ComponentDidMount``` to fetch data from Foursquare API => 
- assign it to ```state.locationsArray```

2. Than you can loop over the ```locationsArray```, using map method

3. Create a new array for markers that hold only the info you need about markers. 

Example:   ```latlng  / title / index```

As ```locationsArray``` has much more detailed objects.

----------
- event handlers are passed from parent component to child to child to child etc

- event handlers passed as props to child to child etc execute ```setState``` update in the GRANDPARENT component (**App.js** in our case)