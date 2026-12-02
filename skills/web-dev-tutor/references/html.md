HTML structures a webpage.
<!DOCTYPE html> declares HTML5.
- `<head>` holds metadata; `<body>` holds visible content.
<!DOCTYPE html>
<html>
<head><title>Page</title></head>
<body><h1>Hello</h1></body>
</html>
Elements have opening and closing tags.
Empty tags do not need closing tags.
Elements can contain text or other elements.
<p>Hello</p>
<br>
<img src="photo.jpg" alt="Photo">
Attributes add extra information.
They go inside the opening tag.
Common: id, class, href, src, alt.
HTML Study Notes
HTML Structure
Core idea
Example
HTML Elements
Core idea
Example
HTML Attributes
Core idea
<a href="about.html">About</a>
- Use `<h1>` to `<h6>`.
<h1> is most important.
Maintain heading order.
<h1>Title</h1>
<h2>Section</h2>
<p> creates a paragraph.
<br> adds a line break.
<hr> adds a horizontal line.
<p>First</p><br><p>Second</p><hr>
<strong> marks importance.
<em> marks emphasis.
<mark> highlights text.
Example
HTML Headings
Core idea
Example
HTML Paragraphs
Core idea
Example
HTML Formatting
Core idea
<p><strong>Important</strong> and <em>emphasized</em>.</p>
Comments are ignored by browsers.
Use them for notes.
Syntax: <!-- comment -->.
<!-- Note -->
<p>Visible text</p>
Use names, HEX, RGB, or HSL.
Apply with CSS.
Keep contrast readable.
<p style="color: blue;">Blue text</p>
Inline CSS uses style.
Internal CSS uses <style>.
External CSS uses a .css file.
Example
HTML Comments
Core idea
Example
HTML Colors
Core idea
Example
HTML CSS
Core idea
<link rel="stylesheet" href="style.css">
<style>p{color:green}</style>
<a> creates links.
href sets destination.
target="_blank" opens new tab.
<a href="https://example.com" target="_blank">Visit</a>
<img> displays images.
src gives file path.
alt describes image.
<img src="cat.jpg" alt="Cat" width="300">
Favicon is the browser-tab icon.
Add it in <head>.
Use .ico, .png, or .svg.
Example
HTML Links
Core idea
Example
HTML Images
Core idea
Example
HTML Favicon
Core idea
<link rel="icon" href="favicon.ico">
<table> creates tables.
<tr> is a row.
- `<th>` is header; `<td>` is data.
<table><tr><th>Name</th></tr><tr><td>Arun</td></tr></table>
<ul> makes bullet lists.
<ol> makes numbered lists.
<li> defines items.
<ul><li>HTML</li><li>CSS</li></ul>
Block elements start on a new line.
Inline elements stay in text flow.
- `<div>` is block; `<span>` is inline.
Example
HTML Tables
Core idea
Example
HTML Lists
Core idea
Example
HTML Block and Inline
Core idea
<div>Block</div><span>Inline</span>
<div> groups content.
Use for layout sections.
Pair with class or id.
<div class="card">Content</div>
class can repeat.
id must be unique.
Both help CSS and JavaScript.
<p class="note">Note</p>
<div id="header">Header</div>
<iframe> embeds another page.
Use src, width, height.
Use trusted sources only.
Example
HTML Div
Core idea
Example
HTML Class and ID
Core idea
Example
HTML Iframes
Core idea
<iframe src="https://example.com"></iframe>
<script> adds JavaScript.
Place before </body> commonly.
JavaScript changes page behavior.
<script>console.log("Hi")</script>
Relative paths point within project.
Absolute paths use full URL.
../ moves up one folder.
<img src="images/cat.jpg" alt="Cat">
<head> holds metadata.
UTF-8 supports most characters.
Viewport enables mobile responsiveness.
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
Example
HTML JavaScript
Core idea
Example
HTML File Paths
Core idea
Example
HTML Head
Core idea
Example
Layout divides page into sections.
Use semantic tags.
CSS controls actual positioning.
<header></header><main></main><footer></footer>
Responsive pages adapt to screens.
Use viewport meta.
Use flexible CSS layouts.
<meta name="viewport" content="width=device-width, initial-scale=1">
Semantic tags describe meaning.
They improve accessibility and SEO.
Prefer them over generic divs.
<article><h2>Title</h2><p>Text</p></article>
HTML Layout
Core idea
Example
HTML Responsive
Core idea
Example
HTML Semantics
Core idea
Example
HTML Details and Dialog
<details> creates expandable content.
<summary> is its visible title.
<dialog> creates popup boxes.
<details><summary>FAQ</summary><p>Answer</p></details>
Entities display special characters.
< becomes &lt;.
> becomes &gt;.
<p>Use &lt;div&gt;</p>
Symbols use entities.
Emojis can be typed directly.
Use sparingly.
<p>&copy; 2026 &#128077;</p>
URL encoding replaces unsafe characters.
Spaces become %20.
Useful in query links.
Core idea
Example
HTML Entities
Core idea
Example
HTML Symbols and Emojis
Core idea
Example
HTML URL Encoding
Core idea
<a href="search.html?q=html%20tutorial">Search</a>
SEO improves search visibility.
Use clear titles and headings.
Add meaningful alt text.
<title>HTML Basics</title>
<h1>Learn HTML</h1>
<form> collects user input.
action sets destination.
method uses GET or POST.
<form action="/submit" method="post">
<input name="name" required>
<button>Submit</button>
</form>
Input type controls accepted data.
Common types: text, email, password, number.
Use specific types for validation.
Example
HTML SEO
Core idea
Example
HTML Forms
HTML Forms
Core idea
Example
HTML Input Types
Core idea
<input type="email" required>
<input type="password" required>
<select> creates dropdown.
<textarea> allows multiline input.
<button> submits or triggers action.
<select><option>Chennai</option></select>
<textarea rows="3"></textarea>
required makes field mandatory.
min, max, and pattern restrict values.
Browsers validate before submit.
<input type="number" min="18" max="60" required>
Canvas draws graphics with JavaScript.
Set width and height.
Use getContext("2d").
Example
HTML Form Elements
Core idea
Example
HTML Validation
Core idea
Example
HTML Graphics, Media, APIs
HTML Canvas
Core idea
<canvas width="200" height="100"></canvas>
SVG creates scalable vector graphics.
It stays sharp at any size.
Useful for icons and shapes.
<svg width="100" height="100"><circle cx="50" cy="50" r="40"/></svg>
<video> plays video.
<audio> plays sound.
controls shows player controls.
<video src="movie.mp4" controls></video>
<audio src="song.mp3" controls></audio>
Use iframe to embed YouTube.
Replace VIDEO_ID.
Set width and height.
Example
HTML SVG
Core idea
Example
HTML Video and Audio
Core idea
Example
HTML YouTube
Core idea
<iframe src="https://www.youtube.com/embed/VIDEO_ID"></iframe>
Gets user location with permission.
Returns latitude and longitude.
Handle errors.
<script>navigator.geolocation.getCurrentPosition(p=>console.log(p.coords))</script>
localStorage persists data.
sessionStorage lasts for session.
Store data as strings.
<script>localStorage.setItem("theme","dark")</script>
Workers run JS in background.
They avoid blocking UI.
Communicate with messages.
<script>const w=new Worker("worker.js")</script>
Example
HTML Geolocation
Core idea
Example
HTML Web Storage
Core idea
Example
HTML Web Workers
Core idea
Example