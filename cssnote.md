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
* The width property specifies the width of an element. If you do not specify a width, then the default is set to auto. This lets the browser determine the element's width based on its content, parent, and display type. For a div element, width: auto makes it expand to fill the full width of its parent container.
* The height property specifies the height of an element. Similarly, the height is auto by default, which means it will adjust to the content inside.
```css
  .box {
      width: 50px;
      min-width: 100px;
      height: 50px;
      min-height: 100px;
      background-color: lightcoral;
    }
```
* CSS prioritizes min-width and min-height over width and height. max-width and max-height restrict dimensions if values exceed their limits.

## CSS Combinators
1. Descendant Combinator
A descendant combinator is used to target elements matched by the second selector if they are nested within an ancestor element that matches the first selector. An ancestor can be a parent, grandparent, or any ancestor further up the document tree.

```css
<figure>
  <img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/relaxing-cat.jpg" alt="Relaxing Cat">
  <figcaption>A relaxing cat with a border</figcaption>
</figure>
```
```css
figure img {
  border: 4px solid red;
}
```
2. Child Combinator
The child combinator (>) in CSS is used to select elements that are direct children of a specified parent element.

```css                                               
<div class="container">                              
  color: blue;                                       
}
  <p>First</p>
  <div>
    <p>Second</p>
  </div>
  <div>
    <p>Third</p>
  </div>
</div>
```
```css                                               
.container > p {
  color: blue;
}
```
3. Next-Sibling Combinator
 The next-sibling combinator (+) in CSS selects an element that immediately follows a specified sibling element. This combinator is useful when you want to apply styles to an element that directly follows another element, allowing for targeted styling based on the element's position relative to its siblings.
```css
img + figcaption {
  border: 4px solid black;
}
```
4. Subsequent-Sibling Combinator
The subsequent-sibling combinator (~) in CSS selects all siblings of a specified element that come after it.
If you want to style all of the paragraph elements that come after the h2 element, then you can use the subsequent-sibling combinator like this:

```css                                               
<link rel="stylesheet" href="styles.css">

<div class="container">
  <h2>Subheading</h2>
  <p>First paragraph.</p>
  <p>Second paragraph.</p>
  <p>Third paragraph.</p>
  <p>Another paragraph element</p>
</div>
```
```css                                               
h2 ~ p {
  color: green;
}
```


 