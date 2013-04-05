If you are using Foundation ZURB, the map navigation may be broken. Add this to your gmaps4rails.css:

```
img,
object,
embed {
  max-width: none !important;
  height: auto;
}
```