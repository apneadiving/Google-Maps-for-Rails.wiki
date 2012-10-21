The main difference is JS is much more OO than in previous versions. Principle is a controller handles the objects creation. Responsibilities are thus better separated and additional methods easier to add.

Every object (eg map, marker...) is defined depending on the map provider (eg Google, Openlayers) but inherits from a main class.

```javascript
//Before:
Gmaps.map.serviceObject;
//Now:
Gmaps.map.getMapObject();
```