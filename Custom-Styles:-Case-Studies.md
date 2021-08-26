# Meetings component

Here are some customisations that can be made in any meetings component. To apply them, follow these steps:
1. Enter to admin panel > Decidim awesome > Custom styles
1. Add a new CSS box (link at the bottom)
1. Copy & Paste the code of the case you want to apply, replacing UPPERCASE WORDS if needed, e.g. URL
1. Select the component(s) to which you want to apply the customisation in "Applicable only in these cases".

Customisations work in Firefox, Chrome and Safari. Not tested in other browsers yet.


## Change avatar in official meetings

To change that grey person 👤, use the following code, replacing URL by the location of the image you want to use as avatar: 

```
/* change default avatar in official meetings */
div#meetings div.author-data span.author__avatar img,
div.view-header div.author-data span.author__avatar img {  
  display: none;  
}
div#meetings div.author-data span.author__avatar,
div.view-header div.author-data span.author__avatar { 
  background-image: url(URL);
  background-size: cover;
  width: 25px;
  height: 25px;
  border-radius: 50%;
  background-position-y: center;
  background-position-x: center;
  background-repeat: no-repeat;
}
```

## Hide map

To hide the map above the meetings list, use the following code in the CSS box and select "meetings" in "Applicable only in these cases":

```
/* hide map in meetings list */
div#map { display: none; } 
```
