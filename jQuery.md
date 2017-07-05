## Intro

jQuery is a cross-platform JavaScript library designed to simplify the client-side scripting of HTML. jQuery, at its core, is a Document Object Model (DOM) manipulation library. The DOM is a tree-structure representation of all the elements of a Web page. jQuery simplifies the syntax for finding, selecting, and manipulating these DOM elements. For example, jQuery can be used for: 
- finding an element in the document with a certain property (e.g. all elements with an h1 tag), 
- changing one or more of its attributes (e.g. color, visibility), or 
- making it respond to an event (e.g. a mouse click).

The Document Object Model (DOM) is a cross-platform and language-independent application programming interface that treats an HTML, XHTML, or XML document as a tree structure wherein each node is an object representing a part of the document. The objects can be manipulated programmatically and any visible changes occurring as a result may then be reflected in the display of the document.

![The DOM](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/DOM-model.svg/428px-DOM-model.svg.png)

The Document Object Model makes it easier for the programmer to imagine the HTML documents he's working on, too. I'm seeing this for the first time and it seems very logical and straightforward.

### A note for the basics and targeting HTML elements

A `<script>` tag is where you would type your JS or jQuery code directly into the HTML document, although a separate .js file is recommended for better documentation and code readability.

`$(document).ready(function() {});` is something you'll always need to write. It runs jQuery only after the website document is loaded. **Any function** called inside the document ready function will be executed once the website is loaded into your web browser.
So, for example:

```
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
  });
</script>
```

You can see that the button(s) on our website will do the animated bounce once the website is loaded. Let's talk about the inner function for a moment. What jQuery basically does is that it assigns a new CSS class to our button(s) _from there_, without us needing to edit the HTML/CSS code manually. The addClass does that. Animated bounce is the name of the class we are specifying. 
For this specific case, the animated bounce class is inside the Animate.css library, so don't forget to include the libraries you need, or else it won't work!

### Targeting elements by class











