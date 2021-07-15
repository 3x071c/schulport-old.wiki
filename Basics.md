## HTML

> `HTML` stands for HyperText Markup Language 

### Prerequisites

 - An up-to-date browser (Recommended: [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer/), [Chromium](https://chromium.woolyss.com), [Google Chrome Dev Channel](https://www.google.com/chrome/dev/))
 - A capable IDE (Highly recommended, especially for this repository: [Visual Studio Code](https://code.visualstudio.com))
 
### Fundamentals

HTML is the dominant markup language for websites. It defines the meaning, structure and content of a page in a declarative, nested manner.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><!-- TAB TITLE --></title>
    <!-- HEAD -->
  </head>
  <body>
    <!-- BODY -->
  </body>
</html>
```

This is the standard boilerplate for HTML5 websites (you can generate it in VSCode with `html:5<tab>`). The head usually also contains references to (external) CSS stylesheets (see the following section if you don't know what this means). The body usually contains the whole page content, as well as references to (external) JavaScript scripts.

### Learn more

[At the MDN Web docs](https://developer.mozilla.org/docs/Web/HTML) | [At w3schools](https://www.w3schools.com/html/)

## CSS

> `CSS` stands for Cascading Style Sheets

### Prerequisites

See the [HTML section](#html)

### Fundamentals

While HTML describes the structure and content of a webpage, CSS describes the style of HTML tags (also called HTML nodes). Pretty much every website you visit uses CSS to make their website look nicer than plain text.

`index.css`:
```css
p {
  color: green;
}
.blue {
  color: blue;
}
#red {
  color: red;
}
```
`index.html`:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Example</title>
    <link rel="stylesheet" href="index.css" /> <!-- Reference the CSS -->
  </head>
  <body>
    <p> <!-- This is a paragraph -->
      Example text in green, because the CSS targets all p elements
    </p>
    <p class='blue'> <!-- classes can belong to multiple nodes in the HTML tree -->
      Example text in blue, because the CSS targets all HTML nodes with a 'blue' class, and overrides the more general 'p' style
    </p>
    <p id='red'> <!-- One id can only belong to one node in the HTML tree -->
      Example text in red, because the CSS targets all HTML nodes with a 'red' id, and overrides the more general 'p' style
    </p>
  </body>
</html>
```

Classes are the most common way to target specific HTML nodes in CSS. They can also be used in JavaScript (see the following section).

### Learn more

[At the MDN web docs](https://developer.mozilla.org/docs/Web/CSS) | [At w3schools](https://www.w3schools.com/css/)

## JS

> `JS` stands for JavaScript

### Prerequisites

See the [HTML section](#html)

### Fundamentals

JavaScript adds interactivity to websites. It allows modification of HTML nodes (also called `DOM` for Document Object Model) and CSS at runtime, often in response to events such as a click on a button.

`index.js`:
```js
document.querySelector('p').style.color = 'orange'; // changes the CSS 'p' style from 'green' to 'orange'
```
`index.css`:
```css
p {
  color: green;
}
.blue {
  color: blue;
}
#red {
  color: red;
}
```
`index.html`:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Example</title>
    <link rel="stylesheet" href="index.css" />
  </head>
  <body>
    <p>
      Example text in orange, because the JS overrides the CSS targeting all p elements
    </p>
    <p class='blue'>
      Example text in blue, because the CSS targets all HTML nodes with a 'blue' class, and overrides the more general 'p' style
    </p>
    <p id='red'>
      Example text in red, because the CSS targets all HTML nodes with a 'red' id, and overrides the more general 'p' style
    </p>
    <script src='index.js' /> <!-- Embed the JS -->
  </body>
</html>
```

### Learn more

[At the MDN web docs](https://developer.mozilla.org/docs/Web/JavaScript) | [At w3schools](https://www.w3schools.com/js/)

## React

### Prerequisites

See the [HTML section](#html)

### Fundamentals

React is a JavaScript library (= third-party script) developed by the Facebook Open Source Initiative. It was written to writing complex, interactive UI easier. Nowadays, it is often used in a framework (such as [NextJS](#nextjs)), making out the whole website. Unlike most other common library paradigms, React has gained popularity by following an HTML-in-JS approach (instead of the standard JS-in-HTML).

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Example</title>
    <link rel="stylesheet" href="index.css" />
  </head>
  <body>
    <script src='https://unpkg.com/react/umd/react.development.js' /> <!-- Get the React library -->
    <script src='https://unpkg.com/react-dom/umd/react-dom.development.js' /> <!-- Get the React-DOM library, a requirement for proper development -->
    <script src='index.js' />
  </body>
</html>
```
`index.js`:
```js
ReactDOM.render(
    <p>This has been rendered with React!</p>
  , document.querySelector('body'));
```

### Learn more

[At the official React website](https://reactjs.org)

## NextJS

### Prerequisites

 - Latest NodeJS and npm version ([get it here](https://nodejs.org))
 - NextJS installed in the current project (for example, via `npm i next`)
 
### Fundamentals

NextJS is a framework around React. It automatically wraps JavaScript code with all the necessary environmental stuff (such as HTML) for your app to work. The entry point for this app lies in `src/pages/index.tsx`.

### Learn more

[At the official NextJS website](https://nextjs.com)