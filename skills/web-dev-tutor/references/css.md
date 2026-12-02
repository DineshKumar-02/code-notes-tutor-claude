CSS controls the visual style of HTML.
It handles color, spacing, fonts, layout, and animation.
CSS separates design from page structure.
p {
color: blue;
}
A rule has a selector, properties, and values.
Selector identifies the HTML element.
Each declaration ends with a semicolon.
h1 {
color: red;
font-size: 32px;
}
Selectors choose which elements receive styles.
Use element, class, ID, and attribute selectors.
Combine selectors for precise targeting.
CSS Study Notes
CSS Introduction
Core idea
Example
CSS Syntax
Core idea
Example
CSS Selectors
Core idea
p { color: gray; }
.card { border: 1px solid #ccc; }
#header { background: navy; }
input[type="email"] { border-color: blue; }
Inline CSS uses the style attribute.
Internal CSS uses a <style> block.
External CSS uses a separate .css file.
<link rel="stylesheet" href="style.css">
Comments explain CSS code.
Browsers ignore comments.
Use /* comment */ syntax.
/* Main heading style */
h1 {
color: purple;
}
Colors can use names, HEX, RGB, or HSL.
Use sufficient contrast for readability.
Apply color to text, backgrounds, and borders.
Example
CSS How To
Core idea
Example
CSS Comments
Core idea
Example
CSS Colors
Core idea
.text {
color: #1e90ff;
background-color: rgb(240, 240, 240);
}
Background properties control color, image, size, and position.
background-color sets a solid color.
background-image adds an image.
.banner {
background-color: lightblue;
background-image: url("pattern.png");
background-size: cover;
}
Borders surround an element.
Control width, style, color, and radius.
border-radius creates rounded corners.
.card {
border: 2px solid black;
border-radius: 10px;
}
Example
CSS Backgrounds
Core idea
Example
CSS Borders
Core idea
Example
CSS Margins
Margin creates space outside an element.
It separates an element from neighbors.
Use margin: auto to center block elements.
.box {
margin: 20px;
}
Padding creates space inside an element.
It sits between content and border.
Padding affects the visible box size.
.card {
padding: 16px;
}
width and height set element size.
Use percentages for responsive layouts.
max-width prevents excessive stretching.
.container {
width: 100%;
max-width: 900px;
}
Core idea
Example
CSS Padding
Core idea
Example
CSS Height and Width
Core idea
Example
Every element is a box.
Order: content, padding, border, margin.
Box model controls total space occupied.
.box {
width: 200px;
padding: 10px;
border: 2px solid black;
margin: 20px;
}
Outline draws a line outside the border.
It does not affect layout space.
Often used for focus indicators.
button:focus {
outline: 2px solid blue;
}
Text properties control alignment, decoration, spacing, and transformation.
text-align positions text horizontally.
text-transform changes letter case.
CSS Box Model
Core idea
Example
CSS Outline
Core idea
Example
CSS Text
Core idea
.title {
text-align: center;
text-transform: uppercase;
}
Font properties control typeface, size, weight, and style.
Use web-safe fonts or web fonts.
font-family sets the preferred font list.
body {
font-family: Arial, sans-serif;
font-size: 16px;
}
Icons can use icon fonts, SVG, or Unicode characters.
Style icons like normal text elements.
SVG icons scale without quality loss.
.icon {
font-size: 24px;
color: green;
}
Example
CSS Fonts
Core idea
Example
CSS Icons
Core idea
Example
CSS Links
Style links using pseudo-classes.
:hover activates on mouse hover.
:visited styles previously visited links.
a { color: blue; }
a:hover { color: red; }
Style list markers, spacing, and position.
list-style-type changes bullet style.
list-style: none removes markers.
ul {
list-style: none;
padding-left: 0;
}
Style table borders, spacing, and alignment.
border-collapse merges cell borders.
Use padding for readable cells.
table {
border-collapse: collapse;
}
th, td {
padding: 8px;
border: 1px solid #ccc;
}
Core idea
Example
CSS Lists
Core idea
Example
CSS Tables
Core idea
Example
display controls how elements appear.
block takes full width; inline flows with text.
flex and grid create modern layouts.
.nav {
display: flex;
}
max-width limits element expansion.
It prevents content from becoming too wide.
Combine with margin: auto for centered layouts.
.page {
max-width: 1000px;
margin: auto;
}
position controls element placement.
relative moves from normal position.
absolute positions relative to nearest positioned ancestor.
fixed stays in place during scroll.
CSS Display
Core idea
Example
CSS Max-width
Core idea
Example
CSS Position
Core idea
.badge {
position: absolute;
top: 10px;
right: 10px;
}
z-index controls stacking order.
Higher values appear above lower values.
It works with positioned elements.
.modal {
position: fixed;
z-index: 100;
}
overflow controls content exceeding its box.
hidden hides extra content.
auto adds scrollbars when needed.
.card {
overflow: auto;
}
Example
CSS Z-index
Core idea
Example
CSS Overflow
Core idea
Example
CSS Float
float moves an element left or right.
Text wraps around floated elements.
Modern layouts usually use Flexbox or Grid.
.image {
float: left;
margin-right: 12px;
}
inline-block flows inline but accepts width and height.
Useful for buttons, badges, and small cards.
It respects padding and margins.
.badge {
display: inline-block;
padding: 4px 8px;
}
Alignment controls horizontal and vertical placement.
Flexbox provides powerful alignment tools.
margin: auto centers block elements.
.center {
display: flex;
justify-content: center;
align-items: center;
}
Core idea
Example
CSS Inline-block
Core idea
Example
CSS Align
Core idea
Example
Combinators describe relationships between selectors.
Space selects descendants.
> selects direct children.
.menu > li {
color: navy;
}
Pseudo-classes style element states.
Common states: hover, focus, active, checked.
They use a single colon.
button:hover {
background: darkblue;
}
Pseudo-elements style parts of an element.
::before and ::after add generated content.
::first-line styles the first line.
.quote::before {
content: "\201C";
}
CSS Combinators
Core idea
Example
CSS Pseudo-classes
Core idea
Example
CSS Pseudo-elements
Core idea
Example
opacity controls transparency.
0 is invisible; 1 is fully visible.
It affects the entire element.
.overlay {
opacity: 0.5;
}
Navigation bars group main links.
Flexbox makes horizontal menus easy.
Keep links accessible and mobile-friendly.
.navbar {
display: flex;
gap: 16px;
}
Dropdowns show menu items on hover or click.
Use position: absolute for the menu.
Keep keyboard accessibility in mind.
.dropdown-menu {
display: none;
position: absolute;
}
.dropdown:hover .dropdown-menu {
CSS Opacity
Core idea
Example
CSS Navigation Bars
Core idea
Example
CSS Dropdowns
Core idea
Example
display: block;
}
Attribute selectors target elements by attributes.
[type="email"] selects email inputs.
Useful for forms and custom components.
input[type="email"] {
border-color: blue;
}
Style inputs, labels, buttons, and focus states.
Use consistent spacing and clear labels.
Highlight invalid fields for usability.
input {
padding: 8px;
border: 1px solid #ccc;
}
input:focus {
border-color: blue;
}
Absolute units include px, pt, and cm.
Relative units include %, em, rem, vw, and vh.
rem scales with root font size.
CSS Attribute Selectors
Core idea
Example
CSS Forms
Core idea
Example
CSS Units
Core idea
.text {
font-size: 1.25rem;
padding: 2vw;
}
Some CSS properties pass from parent to child.
Text color and font often inherit.
Layout properties usually do not inherit.
body {
color: darkslategray;
}
Specificity decides which rule wins.
ID beats class; class beats element selector.
Inline styles have high specificity.
#title { color: red; }
.title { color: blue; }
!important forces a declaration to win.
Use it sparingly.
It can make CSS harder to maintain.
Example
CSS Inheritance
Core idea
Example
CSS Specificity
Core idea
Example
CSS !important
Core idea
.button {
color: red !important;
}
CSS supports calc(), min(), max(), and clamp().
calc() mixes units in calculations.
clamp() creates responsive limits.
.container {
width: calc(100% - 40px);
font-size: clamp(16px, 2vw, 24px);
}
border-radius rounds element corners.
Use percentages for circular shapes.
Individual corners can have separate values.
.avatar {
border-radius: 50%;
}
Gradients blend two or more colors.
Linear gradients move in one direction.
Radial gradients spread from a center point.
Example
CSS Math Functions
Core idea
Example
CSS Rounded Corners
Core idea
Example
CSS Gradients
Core idea
.banner {
background: linear-gradient(to right, blue, purple);
}
box-shadow adds depth to boxes.
text-shadow adds depth to text.
Control offset, blur, spread, and color.
.card {
box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}
Text effects include shadows, outlines, and truncation.
text-overflow: ellipsis adds “...” for overflow.
Use effects without hurting readability.
.title {
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
}
Custom fonts load through @font-face or font services.
Define font family, weight, and source.
Provide fallback fonts.
Example
CSS Shadows
Core idea
Example
CSS Text Effects
Core idea
Example
CSS Custom Fonts
Core idea
@font-face {
font-family: "MyFont";
src: url("myfont.woff2");
}
Transforms move, rotate, scale, or skew elements.
transform changes visual position without affecting layout.
Combine functions in one declaration.
.card:hover {
transform: scale(1.05) rotate(2deg);
}
3D transforms add depth using X, Y, and Z axes.
perspective creates a 3D viewing effect.
Use for cards, flips, and interactive UI.
.card {
transform: perspective(600px) rotateY(20deg);
}
Transitions animate property changes smoothly.
Define property, duration, and timing function.
Commonly used for hover effects.
Example
CSS 2D Transforms
Core idea
Example
CSS 3D Transforms
Core idea
Example
CSS Transitions
Core idea
.button {
transition: background-color 0.3s ease;
}
.button:hover {
background-color: navy;
}
@keyframes defines animation steps.
animation applies the keyframes.
Control duration, delay, iteration, and direction.
@keyframes fade {
from { opacity: 0; }
to { opacity: 1; }
}
.box {
animation: fade 1s ease;
}
Tooltips show extra information on hover or focus.
Use position: absolute for placement.
Keep text short and accessible.
.tooltip:hover::after {
content: "More info";
position: absolute;
}
Example
CSS Animations
Core idea
Example
CSS Tooltips
Core idea
Example
Control image size, border, radius, and object positioning.
object-fit prevents distortion.
Use responsive widths.
img {
max-width: 100%;
border-radius: 8px;
}
object-fit controls how images fill their box.
cover fills the box and crops overflow.
contain shows the full image.
.photo {
width: 300px;
height: 200px;
object-fit: cover;
}
Variables store reusable values.
Define them with --name.
Access them using var(--name).
CSS Image Styling
Core idea
Example
CSS object-fit
Core idea
Example
CSS Variables
Core idea
:root {
--primary: #2563eb;
}
.button {
background: var(--primary);
}
box-sizing controls width calculation.
border-box includes padding and border in width.
It simplifies responsive layouts.
* {
box-sizing: border-box;
}
Media queries apply styles at specific screen sizes.
Use them for responsive design.
Start mobile-first, then add larger-screen rules.
@media (min-width: 768px) {
.menu {
display: flex;
}
}
Example
CSS Box Sizing
Core idea
Example
CSS Media Queries
Core idea
Example
CSS Flexbox
Flexbox aligns items in one dimension.
display: flex creates a flex container.
justify-content controls the main axis.
align-items controls the cross axis.
.row {
display: flex;
justify-content: space-between;
align-items: center;
}
Grid layouts work in two dimensions.
display: grid creates a grid container.
grid-template-columns defines columns.
gap adds space between items.
.layout {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 16px;
}
RWD makes websites work on all screen sizes.
Use fluid widths, flexible images, and media queries.
Design mobile-first for better scalability.
Core idea
Example
CSS Grid
Core idea
Example
CSS Responsive Web Design
Core idea
img {
max-width: 100%;
height: auto;
}
Accessibility makes sites usable for everyone.
Maintain strong color contrast.
Do not remove focus outlines without a replacement.
Support keyboard navigation.
a:focus-visible {
outline: 3px solid #2563eb;
}
Example
CSS Accessibility
Core idea
Example