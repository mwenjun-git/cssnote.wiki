Welcome to the cssnote wiki!
##  Basic Anatomy of a CSS Rule
 *  A CSS rule is made up of two main parts: a selector and a declaration block.
```css
selector {
  property: value;
}
```
 * CSS rules correctly changes the text color of all paragraph elements to blue
```css
p {
  color: blue;
}
```
1. id selectors must start with a hash # symbol.
2. All class selectors must start with a dot (.)
```css
#title,
.subheading {
  color: navy;
}
```
## Meta Viewport Element 
* It's a special HTML meta element that gives the browser instructions on how to control the page's dimensions and scaling on different devices, particularly on mobile phones and tablets.

1. The width=device-width part tells the browser to set the width of the page to match the screen width of the device. 

2. The initial-scale=1.0 sets the initial zoom level when the page is first loaded. A value of 1.0 means that the page is displayed at 100% zoom, without any scaling.

3. It's possible to disable zooming with the user-scalable=no attribute
```css
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
* Many users rely on the ability to zoom for better readability, especially those with visual impairments
```css
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
```
## Width and Height
 