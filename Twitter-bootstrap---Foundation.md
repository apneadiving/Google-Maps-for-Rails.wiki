If you are using twitter bootstrap, the map navigation may appear broken. You need to add this to your bootstrap overrides css:

```scss
#map img { 
  max-width: none;
}
#map label { 
  width: auto; display:inline; 
} 
```